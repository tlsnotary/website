# TLSNotary main vs v0.1.0-beta.1 benchmarks

Run on AWS `c8i.xlarge` (Intel Xeon 6975P-C, 4 vCPU / 7.6 GiB, Debian 13).

## Builds
- Old tag: `v0.1.0-beta.1` (`40a069565a2eaecbb5e691dbc634be20e8498daf`)
- Main: `705f375` (`chore(wasm): upgrade wasm-tracing to 2.1.0 (#1246)`)

## Methodology
- Configs: main's `bench.toml`, `bench_bandwidth_sweep.toml`, `bench_latency_sweep.toml`, `bench_download_sweep.toml`
- Sweeps: default (cable/fiber/mobile_5g), bandwidth (5–1000 Mbps), latency (10–200 ms), response size (1–100 KB)
- Modes: MPC and proxy; TLS 1.2 for both builds; TLS 1.3 for main only (beta.1 has no TLS 1.3)
- Samples: 10 measured + 3 warmups per point (`--samples 10 --samples-override`)
- Defaults: MPC deferred decryption=true, mpc-network=latency; proxy app_latency=50 ms
- Targets: native and browser (WASM)

## Layout
- `beta1/` — 16 CSVs from v0.1.0-beta.1 (`mpc_*` and `proxy_*`, native/browser)
- `main/` — 32 CSVs from main (`tls12_mpc_*`, `tls12_proxy_*`, `tls13_mpc_*`, `tls13_proxy_*`, native/browser)
- `summaries/` — per-suite summaries and `summary-changes.txt` (comparisons/deltas)
