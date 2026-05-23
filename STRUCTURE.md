# NovaBurst — Project Structure Reference

> Every folder in this repo has a single responsibility. This file is the canonical reference.
> When adding a new file, check this guide first to put it in the right place.

---

## Top-Level Layout

```
novaburst/
├── STRUCTURE.md          ← this file
├── README.md
├── Makefile
├── meson.build           ← DPDK data-plane build (Meson + Ninja)
├── novaburst.json        ← default runtime configuration
│
├── src/                  ← C data plane (hot path, zero kernel calls)
├── control/              ← Go control plane (health checks, gRPC, metrics)
├── proto/                ← Protobuf / gRPC definitions
├── cli/                  ← novaburst CLI binary (Go)
├── tui/                  ← Curses TUI live dashboard (Go)
├── tests/                ← All tests (unit, packetdrill, integration, bench)
├── scripts/              ← Machine setup and demo helper scripts
├── deploy/               ← Grafana dashboards and Prometheus config
└── docs/                 ← Architecture docs and demo script
```

---

## `src/` — C Data Plane

The entire hot path lives here. **No kernel syscalls, no heap allocation, no locks on the fast path.**
Built with Meson + Ninja against DPDK 23.11 LTS.

```
src/
├── main.c                ← rte_eal_init(), lcore launch, signal handler
│
├── dpdk/                 ← DPDK initialisation and memory setup
│   ├── init.c / .h       ← rte_eal_init, NIC port config, RSS queue setup
│   └── mempool.c / .h    ← rte_mempool creation, hugepage reservation (INIT-01..07)
│
├── rx/                   ← Packet reception and header parsing
│   ├── poll.c / .h       ← per-lcore rte_eth_rx_burst() poll loop (RX-01, RX-02)
│   └── parser.c / .h     ← Ethernet → IPv4 → TCP header parsing + bounds checks (RX-03..06)
│
├── tx/                   ← Packet transmission
│   └── burst.c / .h      ← rte_eth_tx_burst(), TX drain timer, mbuf free (TX-01..04)
│
├── conn/                 ← Per-lcore connection table
│   ├── table.c / .h      ← rte_hash create/lookup/insert/delete (CONN-01..07)
│   └── record.h          ← conn_record_t struct: state, seq, ack, window, backend_id, ts
│
├── tcp/                  ← TCP state machine
│   ├── statemachine.c/.h ← State transitions: LISTEN→SYN_RCVD→ESTABLISHED→FIN→CLOSED (TCP-01..09)
│   └── synack.c / .h     ← SYN-ACK crafting, ISN generation, retransmit timer (TCP-02, TCP-06..07)
│
├── lb/                   ← L4 load balancer
│   ├── dnat.c / .h       ← In-place DNAT rewrite + checksum recalc / HW offload (LB-03..05)
│   └── hash_ring.c / .h  ← Consistent hash ring, round-robin fallback (LB-01..02, LB-07..09)
│
├── metrics/              ← Per-lcore performance counters and latency tracking
│   ├── counters.c / .h   ← Atomic counters: rx_packets, tx_packets, active_connections, etc.
│   └── histogram.c / .h  ← hdrhistogram integration; NIC HW timestamp → µs latency (§12.2)
│
├── xdp/                  ← AF_XDP fallback mode (used when --mode=xdp)
│   └── socket.c / .h     ← xsk_socket__create, UMEM registration (XDP-01..04)
│
└── common/               ← Shared across all src/ modules
    ├── types.h            ← five_tuple_t, conn_state_t, backend_t — shared type definitions
    ├── log.c / .h         ← JSON structured logger with configurable verbosity
    └── checksum.h         ← Inline IP/TCP checksum helpers (used by tx/ and lb/)
```

---

## `control/` — Go Control Plane

Runs as a **separate goroutine group**, communicating with the data plane via a lock-free
`rte_ring` (ctrl_ring). No Go code touches the hot path.

```
control/
├── main.go               ← Starts healthcheck, gRPC server, and metrics HTTP server
├── go.mod / go.sum
│
├── healthcheck/
│   └── checker.go        ← TCP SYN probe every 500ms per backend; marks healthy/unhealthy
│                            Communicates state changes to data plane via ctrl_ring (HC-01..05)
│
├── grpc/
│   └── server.go         ← gRPC LoadBalancerControl service: Add/Remove/List backends,
│                            GetStats, SetAlgorithm (§10.1, LB-06)
│
├── metrics/
│   └── exporter.go       ← Prometheus HTTP handler at :9100/metrics; reads per-lcore
│                            counters from shared memory (§10.2, NFR 7.3)
│
└── config/
    └── loader.go         ← Parses novaburst.json; hot-reload of control-plane state only
```

---

## `proto/` — Protobuf Definitions

```
proto/
└── novaburstctl.proto    ← gRPC service + message definitions for LoadBalancerControl (§10.1)
                             Generated Go stubs go into control/grpc/gen/
```

---

## `cli/` — novaburst CLI

The `novaburst` binary users interact with. Thin wrapper that calls gRPC or reads /metrics.

```
cli/
├── main.go               ← Cobra root command + flag parsing
└── commands/
    ├── start.go          ← `novaburst start` — launches data plane + control plane (§10.3)
    ├── backend.go        ← `novaburst backend add|remove|list` — delegates to gRPC
    └── stats.go          ← `novaburst stats --watch|--histogram` — polls GetStats gRPC
```

---

## `tui/` — Live TUI Dashboard

```
tui/
└── dashboard.go          ← Curses-based (tcell/tview) live dashboard: pps, Gbps, latency
                             histogram bars, backend health table (§12.3, Goal P1)
```

---

## `tests/` — Test Suite

```
tests/
├── unit/                 ← C unit tests (run with `make test`)
│   ├── test_parser.c     ← Header parser: valid/invalid/truncated packets
│   ├── test_tcp_sm.c     ← TCP state machine transitions; RFC 793 edge cases
│   └── test_hash_ring.c  ← Consistent hash ring distribution + backend removal
│
├── packetdrill/          ← RFC 793 compliance tests via packetdrill
│   └── three_way_handshake.pkt   ← SYN→SYN-ACK→ACK sequence (Risk R03)
│
├── integration/          ← End-to-end tests against a running NovaBurst instance
│   └── e2e_curl_test.sh  ← curl through VIP → backend returns HTTP 200 (AC §17.1)
│
└── bench/                ← pktgen-DPDK load test configurations
    ├── pktgen_5mpps.cfg  ← pktgen config for 5Mpps sustained test
    └── run_bench.sh      ← Automated benchmark: ramp rate, capture latency histogram
```

---

## `scripts/` — Machine Setup and Demo

Run these **before** starting NovaBurst on a fresh machine.

```
scripts/
├── setup_hugepages.sh    ← Reserve 1GB hugepages; updates /etc/default/grub (INIT-01, §14.2)
├── bind_vfio.sh          ← Bind NIC to vfio-pci / uio_pci_generic (INIT-02, §14.1)
├── isolcpus.sh           ← Set isolcpus kernel param to reserve cores for lcores (§14.2)
└── demo.sh               ← Full hackathon demo sequence: start NovaBurst + nginx baseline,
                             run pktgen, open TUI, show side-by-side latency histogram
```

---

## `deploy/` — Observability Stack

```
deploy/
├── grafana/
│   └── dashboard.json    ← Importable Grafana dashboard: pps, latency quantiles,
│                            backend health, drop counters (AC §17.2, Persona B)
└── prometheus/
    └── prometheus.yml    ← Scrape config targeting localhost:9100/metrics
```

---

## `docs/` — Documentation

```
docs/
├── architecture.md       ← Component map, memory layout, process/thread model (§8)
├── benchmarking.md       ← How to run pktgen-DPDK, interpret results, compare kernel baseline
└── demo_script.md        ← Step-by-step hackathon demo script for the judge persona (§3.3)
```

---

## `novaburst.json` — Default Configuration

Root-level config file loaded at startup. Control-plane fields are hot-reloadable; DPDK
fields (pci_addr, lcores, hugepage_size_mb) require a restart. See §11.1 for full schema.

---

## Key Cross-Cutting Rules

| Rule | Reason |
|---|---|
| No heap allocation in `src/` hot path | Meets RX-06; avoids GC / malloc jitter |
| All `src/` counters are atomic (`__atomic_*`) | Per-lcore ownership; no spinlocks on data path |
| Go code never touches packet mbufs | Memory safety boundary; Go GC must not see DPDK memory |
| `control/` ↔ `src/` communicate only via `rte_ring` | Lock-free, bounded latency (HC-04) |
| Tests in `tests/unit/` must run without a real NIC | CI-friendly; use `rte_test` mock environment |
