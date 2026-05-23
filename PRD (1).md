# Product Requirements Document (PRD)
## NovaBurst — DPDK Userspace TCP Stack & L4 Load Balancer

---

| Field | Value |
|---|---|
| **Product Name** | NovaBurst DPDK Userspace TCP Stack |
| **Version** | 0.1.0 — Hackathon MVP |
| **Author** | NovaBurst Engineering |
| **Status** | `DRAFT` |
| **Last Updated** | May 2025 |
| **Classification** | Internal / Confidential |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Goals & Non-Goals](#2-goals--non-goals)
3. [User Personas](#3-user-personas)
4. [Problem Statement](#4-problem-statement)
5. [Proposed Solution](#5-proposed-solution)
6. [Functional Requirements](#6-functional-requirements)
7. [Non-Functional Requirements](#7-non-functional-requirements)
8. [System Architecture](#8-system-architecture)
9. [Data Flow & Packet Lifecycle](#9-data-flow--packet-lifecycle)
10. [API & Interface Specification](#10-api--interface-specification)
11. [Configuration Reference](#11-configuration-reference)
12. [Metrics & Observability](#12-metrics--observability)
13. [Implementation Plan & Milestones](#13-implementation-plan--milestones)
14. [Constraints & Assumptions](#14-constraints--assumptions)
15. [Risk Register](#15-risk-register)
16. [Out of Scope (v0.1)](#16-out-of-scope-v01)
17. [Acceptance Criteria](#17-acceptance-criteria)
18. [Glossary](#18-glossary)

---

## 1. Overview

NovaBurst is a **kernel-bypass, userspace L4 load balancer** built on Intel DPDK. It eliminates the Linux kernel networking stack from the packet data path entirely, delivering:

- **Sub-10µs P99 latency** (vs. 80–200µs for kernel networking)
- **10M packets/sec throughput** on a single 25GbE NIC
- **Zero kernel syscalls** per packet on the hot path
- **Zero memory copies** from NIC to application (zero-copy throughout)

The MVP targets the hackathon demo context: a working prototype that accepts real TCP connections, performs DNAT-based load balancing across a backend pool, and produces a live latency histogram proving the performance advantage over the Linux kernel stack.

---

## 2. Goals & Non-Goals

### 2.1 Goals

| Priority | Goal |
|---|---|
| P0 | DPDK poll-mode driver initialises and drains NIC RX rings without kernel involvement |
| P0 | TCP 3-way handshake (SYN → SYN-ACK → ACK) completes correctly for inbound connections |
| P0 | L4 DNAT rewrites destination IP:port and forwards packets to a configured backend pool |
| P0 | Live latency metrics emitted per lcore (p50/p99/p999 histogram) |
| P1 | AF_XDP fallback mode operational when DPDK-capable NIC is unavailable |
| P1 | Curses-based TUI dashboard showing real-time pps, Gbps, active connections |
| P1 | Side-by-side benchmark against kernel nginx showing ≥10x latency improvement |
| P2 | Health-check loop removes unhealthy backends from rotation within 500ms |
| P2 | Graceful FIN/RST handling for connection teardown |
| P2 | pktgen-DPDK load test at ≥5Mpps without packet drops |

### 2.2 Non-Goals (v0.1)

- TLS/DTLS termination
- TCP out-of-order segment reassembly
- Congestion control (Reno / CUBIC / BBR)
- IPv6 support
- IP fragmentation handling
- Multi-tenant isolation
- Persistent configuration storage (config is in-memory only)
- Windows or macOS support

---

## 3. User Personas

### 3.1 Persona A — The Infrastructure Engineer (`infra-eng`)

> "I run 40-node bare-metal clusters for an HFT firm. Every microsecond of RTT is revenue. I need a load balancer that doesn't add kernel jitter."

**Needs:**
- Drop-in replacement for kernel-based LB (HAProxy / NGINX)
- Single binary, minimal runtime deps
- Observable via Prometheus-compatible metrics
- Survives 24/7 production soak

**Pain points with current tools:**
- HAProxy adds 50–80µs on top of application latency
- Kernel interrupt jitter causes P999 spikes to 400µs+
- `io_uring` reduces syscall count but doesn't eliminate interrupt latency

---

### 3.2 Persona B — The Platform SRE (`platform-sre`)

> "I manage the Kubernetes data plane for a cloud gaming platform. Packet jitter kills player experience. I want something that integrates with our observability stack."

**Needs:**
- Prometheus metrics endpoint
- Grafana dashboard out of the box
- Kubernetes-compatible (future: CNI integration)
- Readable configuration (JSON/YAML)

---

### 3.3 Persona C — The Hackathon Judge (`judge`)

> "I'm a CTO or senior engineer. I want to see something technically deep, with a live demo that makes an undeniable point."

**Needs:**
- Live latency histogram collapsing from 180µs → 8µs on screen
- Clear explanation of *why* the kernel is slow and *how* DPDK bypasses it
- Working prototype, not slides

---

## 4. Problem Statement

### 4.1 Root Cause

The Linux kernel networking stack processes every packet through a sequence of structures designed for generality, not performance:

```
Wire → NIC interrupt → softIRQ → netdev_rx_handler → IP layer →
TCP layer → socket buffer (sk_buff) → userspace copy → application
```

Each step adds latency:

| Source of overhead | Typical cost |
|---|---|
| Hardware interrupt + IRQ handler | 5–15µs |
| softIRQ scheduling | 3–10µs |
| sk_buff allocation + memcpy | 2–8µs |
| Syscall boundary crossing (2×) | 1–3µs per send/recv |
| Lock contention (socket + netdev) | 0–50µs under load |
| **Total (unloaded)** | **~82µs P50** |
| **Total (loaded, P99)** | **~178µs** |

### 4.2 Impact by Industry

| Industry | Problem | Business Cost |
|---|---|---|
| High-Frequency Trading | 180µs RTT through kernel LB | $100M+/yr lost to latency arbitrage |
| 5G Telco (UPF) | Kernel can't meet IMT-2020 1ms E2E | Non-compliant; regulatory exposure |
| Cloud Gaming | 50–80µs jitter added per hop | 3% player retention loss per 1% latency increase |
| CDN / Cloud LB | 15% CPU burned on networking overhead | 10× server overcapacity |

---

## 5. Proposed Solution

### 5.1 Core Concept

Replace the kernel packet path entirely with a DPDK poll-mode loop running in dedicated CPU cores (lcores). The NIC DMA-writes packets directly into hugepage-backed memory buffers (mbufs). The PMD drains these in a tight `while(1)` loop — no interrupts, no syscalls, no context switches.

```
Wire → NIC DMA → hugepage mbuf → PMD poll → RSS queue → lcore →
parse → conn lookup → TCP SM → DNAT rewrite → TX burst → Wire
```

No kernel involvement. No memory copies. No locks on the hot path.

### 5.2 Key Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Packet I/O framework | DPDK 23.11 LTS | Widest NIC support; stable API; Apache 2.0 |
| Data-plane language | C | Zero overhead; full control of memory layout |
| Control-plane language | Go | Safe concurrency for health checks; fast iteration |
| Memory model | rte_mempool + 1GB hugepages | Eliminates TLB misses; pre-allocated; NUMA-local |
| Connection table | rte_hash (cuckoo) | O(1) worst-case; lock-free reads; SIMD key compare |
| Multi-core model | Per-lcore RSS queue ownership | Zero shared state on hot path; no spinlocks |
| LB algorithm | Consistent hash ring (default) | Per-flow affinity; minimal redistribution on backend change |
| Fallback mode | AF_XDP | Any NIC; 20–30µs (still 5x better than kernel) |

---

## 6. Functional Requirements

### 6.1 Initialisation (REQ-INIT)

| ID | Requirement | Priority |
|---|---|---|
| INIT-01 | System MUST reserve 1GB hugepages at startup via `rte_eal_init()` | P0 |
| INIT-02 | System MUST bind target NIC to VFIO or `uio_pci_generic` driver before starting | P0 |
| INIT-03 | System MUST create a per-socket `rte_mempool` with configurable mbuf count (default: 65536) | P0 |
| INIT-04 | System MUST configure RSS with symmetric hash key across N queues (N = lcore count) | P0 |
| INIT-05 | System MUST enable HW TX checksum offload (IP + TCP) if NIC supports it | P1 |
| INIT-06 | System MUST emit startup diagnostics: NIC info, queue count, mempool size, hugepage allocation | P1 |
| INIT-07 | System MUST fail fast with descriptive error if hugepage reservation fails | P0 |

---

### 6.2 Packet Reception (REQ-RX)

| ID | Requirement | Priority |
|---|---|---|
| RX-01 | Each lcore MUST poll its assigned RX queue using `rte_eth_rx_burst()` in a tight loop | P0 |
| RX-02 | Burst size MUST be configurable (default: 32 mbufs per burst) | P1 |
| RX-03 | System MUST parse Ethernet, IPv4, and TCP headers from received mbufs | P0 |
| RX-04 | Non-TCP packets MUST be dropped and counted in `rx_dropped_non_tcp` counter | P1 |
| RX-05 | System MUST extract 5-tuple `{src_ip, dst_ip, src_port, dst_port, proto}` from each TCP packet | P0 |
| RX-06 | System MUST NOT allocate heap memory during packet reception | P0 |

---

### 6.3 Connection Management (REQ-CONN)

| ID | Requirement | Priority |
|---|---|---|
| CONN-01 | System MUST maintain a per-lcore connection table using `rte_hash` keyed on 5-tuple | P0 |
| CONN-02 | Connection table MUST support at least 1M concurrent entries per lcore | P1 |
| CONN-03 | Lookup MUST complete in O(1) time using cuckoo hashing | P0 |
| CONN-04 | New connections (SYN flag set, no existing entry) MUST be allocated a connection record | P0 |
| CONN-05 | Connection records MUST store: state, seq_no, ack_no, window, backend_id, timestamps | P0 |
| CONN-06 | Connections in TIME_WAIT MUST be aged out after 2×MSL (default: 60s) | P2 |
| CONN-07 | System MUST increment `active_connections` gauge on ESTABLISHED and decrement on CLOSED | P1 |

---

### 6.4 TCP State Machine (REQ-TCP)

| ID | Requirement | Priority |
|---|---|---|
| TCP-01 | System MUST implement TCP states: LISTEN, SYN_RCVD, ESTABLISHED, FIN_WAIT_1, FIN_WAIT_2, TIME_WAIT, CLOSED | P0 |
| TCP-02 | System MUST respond to SYN with a valid SYN-ACK (correct seq/ack, window size, MSS option) | P0 |
| TCP-03 | System MUST transition to ESTABLISHED on receipt of ACK completing the 3-way handshake | P0 |
| TCP-04 | System MUST respond to FIN with FIN-ACK and transition to FIN_WAIT states | P2 |
| TCP-05 | System MUST send RST for packets arriving on unknown connections in non-SYN state | P1 |
| TCP-06 | System MUST implement a retransmit timer using `rte_timer` for unacknowledged SYN-ACKs | P1 |
| TCP-07 | SYN-ACK retransmit MUST be attempted up to 3 times before dropping the connection | P1 |
| TCP-08 | System MUST set the IP TTL to 64 on all generated packets | P1 |
| TCP-09 | Out-of-order segment handling is NOT required in v0.1 — drop and rely on client retransmit | P0 |

---

### 6.5 L4 Load Balancer (REQ-LB)

| ID | Requirement | Priority |
|---|---|---|
| LB-01 | System MUST maintain a backend pool of `{ip, port, weight, health}` entries | P0 |
| LB-02 | Backend selection MUST use consistent hash ring by default (configurable to round-robin) | P0 |
| LB-03 | System MUST rewrite destination IP and port (DNAT) in-place on the mbuf | P0 |
| LB-04 | System MUST recalculate IP and TCP checksums after DNAT rewrite (or offload to HW) | P0 |
| LB-05 | Per-flow backend affinity MUST be maintained for the lifetime of the connection | P0 |
| LB-06 | Backend pool MUST be updatable at runtime via control-plane gRPC without restart | P2 |
| LB-07 | Unhealthy backends MUST be removed from the hash ring within 500ms of health-check failure | P1 |
| LB-08 | System MUST support a minimum of 256 backends in the pool | P1 |
| LB-09 | System MUST log backend add/remove events with timestamp | P1 |

---

### 6.6 Health Checks (REQ-HC)

| ID | Requirement | Priority |
|---|---|---|
| HC-01 | A dedicated control-plane goroutine MUST probe each backend with a TCP SYN every 500ms | P1 |
| HC-02 | A backend MUST be marked unhealthy after 2 consecutive failed probes | P1 |
| HC-03 | A backend MUST be re-added to rotation after 3 consecutive successful probes | P1 |
| HC-04 | Health check state changes MUST be communicated to data-plane lcores via a lock-free ring | P1 |
| HC-05 | Health check results MUST be exposed via the metrics endpoint | P1 |

---

### 6.7 Packet Transmission (REQ-TX)

| ID | Requirement | Priority |
|---|---|---|
| TX-01 | System MUST transmit packets using `rte_eth_tx_burst()` without kernel involvement | P0 |
| TX-02 | TX path MUST drain partial batches via a timer to avoid head-of-line blocking | P1 |
| TX-03 | System MUST NOT drop packets due to TX ring full without incrementing `tx_ring_full` counter | P1 |
| TX-04 | System MUST free mbufs back to the mempool immediately after successful TX | P0 |

---

### 6.8 AF_XDP Fallback Mode (REQ-XDP)

| ID | Requirement | Priority |
|---|---|---|
| XDP-01 | System MUST compile and run in AF_XDP mode when `--mode=xdp` flag is passed | P1 |
| XDP-02 | AF_XDP mode MUST use UMEM registered with the kernel via `xsk_socket__create()` | P1 |
| XDP-03 | AF_XDP mode MUST achieve ≥1Mpps on any kernel 5.10+ NIC | P1 |
| XDP-04 | All functional requirements REQ-TCP and REQ-LB MUST be met in AF_XDP mode | P1 |

---

## 7. Non-Functional Requirements

### 7.1 Performance

| Metric | Target | Measurement Method |
|---|---|---|
| Latency P50 | ≤ 6µs | NIC hardware timestamps via pktgen-DPDK |
| Latency P99 | ≤ 10µs | NIC hardware timestamps via pktgen-DPDK |
| Latency P999 | ≤ 25µs | NIC hardware timestamps via pktgen-DPDK |
| Max throughput | ≥ 10Mpps on 25GbE NIC | pktgen-DPDK at 100% line rate |
| New connections/sec | ≥ 1M/sec | SYN flood test with connection tracking enabled |
| Packet drop rate | 0% at 5Mpps | 30-minute soak test |
| CPU efficiency | ≤ 1.2 lcores per Mpps | `htop` + per-lcore cycle counter |
| Memory per connection | ≤ 256 bytes | RSS of process at 1M concurrent connections |

### 7.2 Reliability

- System MUST run without crash or memory leak for ≥ 30 minutes under 5Mpps sustained load
- System MUST recover from backend failure within 500ms (health-check convergence)
- System MUST NOT drop packets silently — all drops must increment a counter

### 7.3 Operability

- System MUST start from cold in ≤ 10 seconds including hugepage reservation
- System MUST emit structured logs (JSON) to stderr at configurable verbosity levels
- System MUST expose a `/metrics` HTTP endpoint in Prometheus text format
- Configuration MUST be reloadable without process restart (control-plane state only)

### 7.4 Portability

- System MUST build on Linux kernel 5.10+ (DPDK 23.11 minimum)
- System MUST build on Ubuntu 22.04 LTS and RHEL 9.x
- System MUST support Intel i350, X520, X710, and X810 NIC families in DPDK mode
- AF_XDP mode MUST work on any NIC with an upstream XDP driver

### 7.5 Security

- System MUST NOT execute any packet payload as code
- System MUST validate all packet header fields before use (length bounds checks)
- System MUST drop packets with invalid IP/TCP header lengths immediately
- Control-plane gRPC endpoint MUST be localhost-only by default

---

## 8. System Architecture

### 8.1 Component Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                        DPDK Userspace Plane                         │
│                                                                     │
│  ┌──────────┐    ┌──────────────┐    ┌──────────────────────────┐  │
│  │   NIC    │───▶│  PMD Poll    │───▶│   RSS → per-lcore queue  │  │
│  │ HW rings │    │  rte_eth_rx  │    │   (lockless, no IRQ)     │  │
│  └──────────┘    └──────────────┘    └────────────┬─────────────┘  │
│                                                   │                 │
│                                        ┌──────────▼──────────┐     │
│                                        │    Header Parser     │     │
│                                        │  eth / ip / tcp      │     │
│                                        └──────────┬──────────┘     │
│                                                   │                 │
│                                        ┌──────────▼──────────┐     │
│                                        │  Connection Lookup   │     │
│                                        │  rte_hash (cuckoo)  │     │
│                                        └──────────┬──────────┘     │
│                                                   │                 │
│                               ┌───────────────────▼─────────────┐  │
│                               │         TCP State Machine        │  │
│                               │  LISTEN→SYN_RCVD→ESTABLISHED→…  │  │
│                               └───────────────────┬─────────────┘  │
│                                                   │                 │
│                               ┌───────────────────▼─────────────┐  │
│                               │       L4 Load Balancer          │  │
│                               │   DNAT rewrite + hash ring      │  │
│                               └───────────────────┬─────────────┘  │
│                                                   │                 │
│                               ┌───────────────────▼─────────────┐  │
│                               │       TX Burst                  │  │
│                               │  rte_eth_tx_burst (zero-copy)   │  │
│                               └─────────────────────────────────┘  │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │            NUMA-aware Mempool (rte_mempool)                 │   │
│  │        hugepages · socket-local · zero malloc               │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                        Control Plane (Go)                           │
│   Health check goroutines │ gRPC config API │ Prometheus /metrics   │
└─────────────────────────────────────────────────────────────────────┘
```

### 8.2 Process & Thread Model

```
main process
├── lcore 0  →  main/control  (rte_eal_remote_launch: config, timers)
├── lcore 1  →  RX/TX worker  (queue 0, pinned to CPU core 1)
├── lcore 2  →  RX/TX worker  (queue 1, pinned to CPU core 2)
└── lcore N  →  RX/TX worker  (queue N-1, pinned to CPU core N)

Go control plane (separate goroutines, communicate via shared mem ring)
├── health_check_loop()   — TCP probe every 500ms per backend
├── metrics_server()      — HTTP /metrics Prometheus endpoint
└── grpc_config_server()  — runtime backend pool management
```

### 8.3 Memory Layout

```
hugepage region (1GB pages, NUMA-local)
├── rte_mempool[socket=0]
│   ├── mbuf[0..65535]   ← NIC DMA writes here (RX)
│   └── mbuf pool for TX crafted packets (SYN-ACK, RST)
├── rte_hash[conn_table]  ← per-lcore, 1M entries
└── rte_ring[ctrl_ring]   ← health-check updates → data plane
```

---

## 9. Data Flow & Packet Lifecycle

### 9.1 Inbound SYN (New Connection)

```
1.  Wire → NIC ASIC: DMA-write packet into pre-allocated mbuf (hugepage)
2.  PMD poll: rte_eth_rx_burst() drains RX descriptor ring → array of mbuf*
3.  RSS hash: NIC computed 5-tuple hash; steered to lcore-owned queue
4.  Header parse: rte_ether_hdr* → rte_ipv4_hdr* → rte_tcp_hdr* (offset arithmetic, zero copy)
5.  Bounds check: validate IP total_len, TCP data_offset; drop if invalid
6.  5-tuple extract: {src_ip, dst_ip, sport, dport, proto=TCP}
7.  rte_hash_lookup(): MISS → new connection
8.  Backend select: consistent_hash(5-tuple) → backend[i]
9.  rte_hash_add(): insert conn record {state=SYN_RCVD, seq, ack, backend_id, ts}
10. Craft SYN-ACK: reuse mbuf or alloc from pool; set flags, seq=ISN, ack=client_seq+1
11. DNAT: overwrite dst_ip=backend_ip, dst_port=backend_port; recalc checksums (or HW offload)
12. rte_eth_tx_burst(): push mbuf to TX ring; NIC DMA sends to wire
13. Counter: new_connections++, tx_packets++
```

### 9.2 Established Flow (Data Packet)

```
1–4. Same as above (wire → parse)
5.  rte_hash_lookup(): HIT → conn record {state=ESTABLISHED, backend_id}
6.  DNAT rewrite: dst_ip/port → stored backend; update seq/ack tracking
7.  TX burst → wire
8.  Counter: tx_packets++, tx_bytes += pkt_len
```

### 9.3 Connection Teardown (FIN)

```
1–5. Same as above
6.  TCP flag: FIN set → transition state ESTABLISHED → FIN_WAIT_1
7.  Send FIN-ACK to client
8.  Await client ACK → FIN_WAIT_2
9.  After 2×MSL timeout (rte_timer) → TIME_WAIT → CLOSED
10. rte_hash_del(): remove connection record
11. Counter: active_connections--, closed_connections++
```

---

## 10. API & Interface Specification

### 10.1 Control Plane gRPC API

```protobuf
syntax = "proto3";
package novaburstctl;

service LoadBalancerControl {
  // Add a backend to the pool
  rpc AddBackend(BackendSpec) returns (OpResult);

  // Remove a backend by address
  rpc RemoveBackend(BackendAddr) returns (OpResult);

  // List all backends and health status
  rpc ListBackends(Empty) returns (BackendList);

  // Get real-time stats snapshot
  rpc GetStats(Empty) returns (StatsSnapshot);

  // Update LB algorithm (consistent_hash | round_robin | least_conn)
  rpc SetAlgorithm(AlgorithmConfig) returns (OpResult);
}

message BackendSpec {
  string ip         = 1;
  uint32 port       = 2;
  uint32 weight     = 3;  // 1–100
}

message BackendAddr {
  string ip   = 1;
  uint32 port = 2;
}

message StatsSnapshot {
  uint64 rx_pps           = 1;
  uint64 tx_pps           = 2;
  double rx_gbps          = 3;
  uint64 active_conns     = 4;
  uint64 new_conns_per_sec = 5;
  double p50_latency_us   = 6;
  double p99_latency_us   = 7;
  double p999_latency_us  = 8;
}
```

### 10.2 Prometheus Metrics Endpoint

**Endpoint:** `GET http://localhost:9100/metrics`

```
# HELP novaburst_rx_packets_total Total packets received
# TYPE novaburst_rx_packets_total counter
novaburst_rx_packets_total{lcore="0"} 104857600

# HELP novaburst_tx_packets_total Total packets transmitted
# TYPE novaburst_tx_packets_total counter
novaburst_tx_packets_total{lcore="0"} 104812344

# HELP novaburst_active_connections Current active TCP connections
# TYPE novaburst_active_connections gauge
novaburst_active_connections 42319

# HELP novaburst_rx_dropped_total Dropped packets by reason
# TYPE novaburst_rx_dropped_total counter
novaburst_rx_dropped_total{reason="non_tcp"} 0
novaburst_rx_dropped_total{reason="invalid_header"} 12
novaburst_rx_dropped_total{reason="tx_ring_full"} 0

# HELP novaburst_latency_us Latency histogram in microseconds
# TYPE novaburst_latency_us summary
novaburst_latency_us{quantile="0.5"}  4.1
novaburst_latency_us{quantile="0.99"} 8.7
novaburst_latency_us{quantile="0.999"} 21.3

# HELP novaburst_backend_health Backend health status (1=healthy, 0=unhealthy)
# TYPE novaburst_backend_health gauge
novaburst_backend_health{backend="10.0.0.1:8080"} 1
novaburst_backend_health{backend="10.0.0.2:8080"} 1
novaburst_backend_health{backend="10.0.0.3:8080"} 0
```

### 10.3 CLI Interface

```bash
# Start with full DPDK mode
novaburst start \
  --pci 0000:01:00.0 \          # NIC PCI address
  --lcores 1-4 \                # CPU cores for data plane
  --listen 0.0.0.0:80 \        # VIP address
  --backends 10.0.0.1:8080,10.0.0.2:8080,10.0.0.3:8080 \
  --algorithm consistent_hash \
  --mbuf-count 65536 \
  --burst-size 32

# Start in AF_XDP fallback mode
novaburst start --mode=xdp --iface eth0 --listen 0.0.0.0:80 ...

# Runtime management
novaburst backend add --ip 10.0.0.4 --port 8080 --weight 50
novaburst backend remove --ip 10.0.0.3 --port 8080
novaburst backend list
novaburst stats --watch           # live stats every 1s
novaburst stats --histogram       # latency histogram
```

---

## 11. Configuration Reference

### 11.1 Configuration File (`novaburst.json`)

```json
{
  "mode": "dpdk",
  "listen": {
    "ip": "0.0.0.0",
    "port": 80
  },
  "dpdk": {
    "pci_addr": "0000:01:00.0",
    "lcores": [1, 2, 3, 4],
    "mbuf_count": 65536,
    "burst_size": 32,
    "hugepage_size_mb": 1024,
    "rss_queues": 4,
    "tx_offload_checksum": true
  },
  "load_balancer": {
    "algorithm": "consistent_hash",
    "backends": [
      { "ip": "10.0.0.1", "port": 8080, "weight": 100 },
      { "ip": "10.0.0.2", "port": 8080, "weight": 100 },
      { "ip": "10.0.0.3", "port": 8080, "weight": 50  }
    ]
  },
  "health_check": {
    "interval_ms": 500,
    "unhealthy_threshold": 2,
    "healthy_threshold": 3,
    "timeout_ms": 200
  },
  "tcp": {
    "mss": 1460,
    "initial_window": 65535,
    "syn_ack_retries": 3,
    "time_wait_seconds": 60
  },
  "metrics": {
    "enabled": true,
    "port": 9100,
    "histogram_buckets_us": [1, 5, 10, 25, 50, 100, 200, 500]
  },
  "logging": {
    "level": "info",
    "format": "json"
  }
}
```

---

## 12. Metrics & Observability

### 12.1 Per-lcore Counters (Atomic, updated on data path)

| Counter | Type | Description |
|---|---|---|
| `rx_packets` | Counter | Total packets received from NIC |
| `rx_bytes` | Counter | Total bytes received |
| `tx_packets` | Counter | Total packets transmitted |
| `tx_bytes` | Counter | Total bytes transmitted |
| `rx_dropped_non_tcp` | Counter | Dropped: not TCP |
| `rx_dropped_invalid` | Counter | Dropped: invalid header bounds |
| `tx_ring_full` | Counter | TX ring full; packet dropped |
| `new_connections` | Counter | New SYN received → connection created |
| `active_connections` | Gauge | Current ESTABLISHED connections |
| `closed_connections` | Counter | Total connections closed cleanly |
| `rst_sent` | Counter | RST packets sent |
| `synack_retransmits` | Counter | SYN-ACK retransmit attempts |

### 12.2 Latency Tracking

Latency is measured using **NIC hardware timestamps** (nanosecond precision via Intel FM10K / i40e PTP):

```
rx_timestamp  = mbuf->ol_flags & PKT_RX_TIMESTAMP → mbuf->timestamp (ns)
tx_timestamp  = rte_eth_timesync_read_tx_timestamp()
latency       = tx_timestamp - rx_timestamp
```

Published to `hdrhistogram` structure; exported as Prometheus quantiles and as raw histogram data for Grafana.

### 12.3 TUI Dashboard Layout

```
┌─ NovaBurst Live Stats ──────────────────────────────────────────────┐
│  RX: 10,412,331 pps   TX: 10,389,042 pps   Throughput: 24.8 Gbps   │
├──────────────────────────────────────────────────────────────────────┤
│  Active Conns: 42,319    New/sec: 1,204,311    Drops: 0             │
├──────────────────────────────────────────────────────────────────────┤
│  LATENCY HISTOGRAM (µs)                                              │
│                                                                      │
│  p50  ████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  4.1µs              │
│  p99  ████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  8.7µs              │
│  p999 ████████████████░░░░░░░░░░░░░░░░░░░░░░░░  21.3µs             │
│  kern ████████████████████████████████████████  178µs  [BASELINE]  │
├──────────────────────────────────────────────────────────────────────┤
│  BACKENDS                                                            │
│  10.0.0.1:8080  ● HEALTHY  conns: 14,121  pps: 3.4M               │
│  10.0.0.2:8080  ● HEALTHY  conns: 14,098  pps: 3.4M               │
│  10.0.0.3:8080  ○ UNHEALTHY  last_fail: 00:00:02 ago              │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 13. Implementation Plan & Milestones

### 13.1 Hackathon Sprint (36 Hours)

| Phase | Time | Owner | Deliverable | Exit Criteria |
|---|---|---|---|---|
| **P0: Env setup** | 0–4h | Infra | hugepages, VFIO bind, `rte_eal_init`, smoke test | `rte_eth_rx_burst()` returns mbufs |
| **P1: Poll loop** | 4–12h | Kernel | PMD poll, header parser, conn table, TX burst | Ping to self returns; pcap unit tests pass |
| **P2: TCP SM + LB** | 12–20h | Kernel | TCP state machine, SYN-ACK crafting, DNAT, health checks | `curl` through NovaBurst returns HTTP 200 from backend |
| **P3: Metrics** | 20–28h | Full team | Per-lcore counters, pktgen load, curses TUI, hdrhistogram | TUI shows live pps; latency histogram renders |
| **P4: Polish** | 28–36h | Full team | 30m soak, arch doc, demo rehearsal, slides | Zero drops at 5Mpps for 30min; demo script rehearsed 3× |

### 13.2 MVP Scope Boundary

```
IN SCOPE (v0.1)                    OUT OF SCOPE (v0.2+)
─────────────────────────────      ─────────────────────────────────
TCP 3-way handshake                Out-of-order reassembly
DNAT L4 load balancing             Congestion control (Reno/CUBIC)
Consistent hash backend select     TLS termination
Per-lcore stats + histogram        IPv6
Health check (TCP SYN probe)       IP fragmentation
AF_XDP fallback mode               Kubernetes CNI plugin
Curses TUI dashboard               Multi-tenant isolation
pktgen-DPDK benchmark              Persistent config storage
```

### 13.3 Post-Seed Roadmap

| Quarter | Milestone |
|---|---|
| Q3 2025 | Out-of-order reassembly, Reno CC, TLS via BoringSSL DPDK integration |
| Q4 2025 | Kubernetes CNI plugin, Helm chart, eBPF control plane, k8s operator |
| Q1 2026 | IPv6 dual-stack, HTTP/3 / QUIC gateway, QUIC LB |
| Q2 2026 | Multi-tenant isolation, audit logging, FIPS 140-2 mode |
| Q3–Q4 2026 | Series A: 3 production deployments, $2M ARR, SOC 2 Type II |

---

## 14. Constraints & Assumptions

### 14.1 Constraints

| Constraint | Detail |
|---|---|
| **Hardware** | Full DPDK PMD mode requires NIC with DPDK driver (Intel i350/X520/X710/X810, Mellanox CX4+) |
| **OS** | Linux kernel ≥ 5.10; IOMMU enabled for VFIO; `vfio-pci` module loaded |
| **CPU** | At minimum, 2 dedicated CPU cores must be isolatable (not used by kernel scheduler) |
| **Memory** | Minimum 2GB free RAM for 1GB hugepages + mempool + OS overhead |
| **Build** | DPDK 23.11 LTS + Meson + Ninja; Go 1.21+ for control plane |
| **Privileges** | Data-plane process must run as root or with `CAP_NET_ADMIN` + `CAP_IPC_LOCK` |
| **Time budget** | Hackathon: 36 hours wall-clock from start to demo |

### 14.2 Assumptions

- The demo machine has at least one DPDK-capable NIC OR supports AF_XDP (kernel ≥ 5.10)
- Backends are reachable at L3 from the machine running NovaBurst
- The benchmarking machine is not shared with other high-CPU workloads during demo
- `isolcpus` kernel parameter is set to isolate lcore CPUs from the kernel scheduler
- hugepages are reserved early in the boot sequence (not on-demand) to guarantee contiguous allocation

---

## 15. Risk Register

| ID | Risk | Probability | Severity | Mitigation |
|---|---|---|---|---|
| R01 | No DPDK-capable NIC on demo machine | Medium | High | AF_XDP fallback mode; also works in VM with virtio-net + DPDK |
| R02 | hugepage allocation failure (fragmented memory) | Low | High | Reserve hugepages at boot via `GRUB_CMDLINE_LINUX="hugepagesz=1G hugepages=2"` |
| R03 | TCP sequence number bugs cause connection resets | Medium | High | packetdrill-based RFC 793 compliance tests before demo; shadow-mode testing |
| R04 | RSS asymmetry: return path flows miss per-lcore table | Medium | Medium | Symmetric RSS hash key (Intel Toeplitz key); or connection table shared via lock-free ring |
| R05 | TX ring overflow at peak load drops packets | Low | Medium | TX drain timer ensures ring never fills; `tx_ring_full` counter alerts if it does |
| R06 | rte_hash collision causes incorrect backend routing | Low | High | rte_hash has 1% collision rate at 80% load; keep table at <70% capacity |
| R07 | Demo machine IRQ affinity conflicts with DPDK lcores | Medium | Medium | Pin IRQs to non-lcore CPUs via `irqbalance --banirq` before demo |
| R08 | Go GC pause affects control-plane health check timing | Low | Low | Health check goroutine is off critical path; GC pause <5ms; 500ms probe interval absorbs it |

---

## 16. Out of Scope (v0.1)

The following are explicitly deferred. Any PR touching these areas in the hackathon sprint will be rejected.

- **TLS/DTLS:** NovaBurst v0.1 is L4-only; TLS is an application-layer concern
- **Out-of-order reassembly:** Client retransmit handles this; adds 500+ lines of stateful reassembly logic
- **Congestion control:** Reno/CUBIC require RTT estimation and window management not present in MVP TCP SM
- **IPv6:** IPv6 header parsing and flow label handling deferred to v0.2
- **IP fragmentation:** Fragment reassembly is complex; all jumbo frame workloads use Path MTU discovery
- **Kubernetes integration:** CNI plugin requires netlink and cgroup integration; roadmap item Q4 2025
- **Windows / macOS:** DPDK has limited Windows support; not a target market in the seed phase
- **Persistent storage:** All configuration is in-memory; restart reloads from config file
- **Multi-tenancy:** Single-tenant only in v0.1; namespace isolation is a v0.3 feature

---

## 17. Acceptance Criteria

### 17.1 P0 — Must pass before demo

- [ ] `novaburst start` completes without error on a machine with DPDK-capable NIC or AF_XDP support
- [ ] `curl http://<VIP>:80/` through NovaBurst returns HTTP 200 from a real backend server
- [ ] TCP 3-way handshake visible in `tcpdump` on the backend interface (confirming DNAT is working)
- [ ] pktgen-DPDK at 5Mpps for 5 minutes shows 0 packet drops in `novaburst stats`
- [ ] P99 latency ≤ 10µs under 1Mpps load (hardware timestamp measurement)
- [ ] Kernel baseline (nginx) shows ≥ 5× higher P99 latency than NovaBurst on same hardware

### 17.2 P1 — Should pass before demo

- [ ] TUI dashboard renders correctly with live-updating pps, Gbps, latency histogram
- [ ] Removing a backend from the pool (via CLI) stops traffic to that backend within 500ms
- [ ] `GET /metrics` returns valid Prometheus text with all counters and latency quantiles
- [ ] AF_XDP mode starts and forwards traffic on a non-DPDK NIC
- [ ] 30-minute soak test at 3Mpps completes with 0 crashes, 0 drops, 0 mbuf leaks

### 17.3 P2 — Nice to have for demo

- [ ] Graceful FIN teardown (no RST storms when client closes connection)
- [ ] SYN-ACK retransmit fires after 1s timeout for unacknowledged connections
- [ ] gRPC `AddBackend` / `RemoveBackend` API functional
- [ ] Grafana dashboard JSON importable and showing live data

---

## 18. Glossary

| Term | Definition |
|---|---|
| **DPDK** | Data Plane Development Kit — open-source userspace packet I/O framework |
| **PMD** | Poll-Mode Driver — NIC driver that busy-polls the HW ring instead of using interrupts |
| **lcore** | DPDK logical core — a pinned CPU thread dedicated to one task |
| **mbuf** | DPDK memory buffer — fixed-size packet container in a hugepage pool |
| **rte_hash** | DPDK's lockless cuckoo hash table; O(1) lookup |
| **RSS** | Receive Side Scaling — NIC hardware distributes flows across RX queues via hash |
| **DNAT** | Destination NAT — rewrite destination IP:port in-place on the packet |
| **5-tuple** | `{src_ip, dst_ip, src_port, dst_port, protocol}` — unique flow identifier |
| **hugepages** | Large memory pages (2MB/1GB) that reduce TLB pressure for high-throughput I/O |
| **AF_XDP** | Linux socket family bypassing the network stack while remaining NIC-agnostic |
| **rte_mempool** | DPDK memory pool — pre-allocated, NUMA-local, zero malloc at runtime |
| **ISN** | Initial Sequence Number — randomly chosen TCP sequence number for new connections |
| **MSL** | Maximum Segment Lifetime — time before a TCP segment is assumed dead (default 30s) |
| **P99 latency** | 99th percentile latency — worst-case for 99 out of 100 packets |
| **VFIO** | Virtual Function I/O — Linux mechanism for safe userspace device access via IOMMU |
| **pktgen-DPDK** | DPDK-based packet generator capable of hardware-rate traffic generation |
| **hdrhistogram** | High Dynamic Range histogram — nanosecond-precision latency tracking |
| **cuckoo hash** | Hash table using two hash functions; guarantees O(1) worst-case lookup |
| **VIP** | Virtual IP — the load balancer's front-end IP address clients connect to |
| **ACV** | Annual Contract Value — recurring revenue per customer per year |

---

*End of Document*

---
> **Document Control**
> This PRD is a living document. Changes to P0 requirements require sign-off from the CTO.
> Changes to P1/P2 requirements may be made by the engineering lead.
> All changes must be reflected in the acceptance criteria table before implementation.
