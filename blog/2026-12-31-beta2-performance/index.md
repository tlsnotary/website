---
slug: beta2-performance-tls13
title: "Beta.2 performance and TLS 1.3 support"
authors: [dan]
tags: [benchmarks, performance]
date: 2026-12-31
image: https://github.com/themighty1.png
---

Beta.2 brings **TLS 1.3 support** and further performance improvements across MPC and proxy modes.

<!-- truncate -->

## TL;DR

On the same 1 KB request / 2 KB response workload (TLS 1.2, apples-to-apples):

- **MPC native:** **5.9–6.3% faster** than beta.1.
- **MPC browser (WASM):** **7.0–8.8% faster** than beta.1.
- **Proxy native:** **5.4–7.4% faster** than beta.1.
- **Proxy browser (WASM):** **2.3–4.4% faster** than beta.1.
- **TLS 1.3 support:** new in beta.2. Proxy over TLS 1.3 is **8–14% faster** than beta.1 over TLS 1.2; MPC over TLS 1.3 trades ~15% more MPC traffic for ~10–15 fewer round trips.

## Benchmark results

| | Cable | Fiber | Mobile 5G |
|---|---:|---:|---:|
| **MPC native (TLS 1.2)** | **12.63 s** (**−5.9%**) | **3.28 s** (**−6.3%**) | **9.10 s** (**−6.1%**) |
| **MPC browser (WASM, TLS 1.2)** | **13.56 s** (**−7.0%**) | **4.14 s** (**−8.8%**) | **10.02 s** (**−7.4%**) |
| **Proxy native (TLS 1.2)** | **1.34 s** (**−5.4%**) | **0.88 s** (**−7.4%**) | **1.31 s** (**−6.2%**) |
| **Proxy browser (WASM, TLS 1.2)** | **2.08 s** (**−2.3%**) | **1.61 s** (**−4.0%**) | **2.02 s** (**−4.4%**) |

*Beta.1 → Beta.2. Bold percentages indicate improvement. The TLS 1.2 comparison isolates non-TLS changes.*

### TLS 1.3 on Beta.2

Beta.1 has no TLS 1.3 support. Comparing Beta.2 TLS 1.3 against Beta.2 TLS 1.2:

| | Cable | Fiber | Mobile 5G |
|---|---:|---:|---:|
| **MPC native** | 14.27 s (+13.0%) | 3.48 s (+6.1%) | 10.07 s (+10.7%) |
| **MPC browser (WASM)** | 15.06 s (+11.1%) | 4.26 s (+2.8%) | 10.83 s (+8.2%) |
| **Proxy native** | **1.27 s** (**−5.2%**) | **0.81 s** (**−8.0%**) | **1.23 s** (**−6.1%**) |
| **Proxy browser (WASM)** | **1.97 s** (**−5.4%**) | **1.48 s** (**−8.2%**) | **1.89 s** (**−6.7%**) |

*TLS 1.2 → TLS 1.3 on Beta.2. MPC TLS 1.3 sends ~15% more MPC traffic, but also uses fewer serialized round trips.*

## Detailed performance analysis

### Upload bandwidth (native, TLS 1.2 vs TLS 1.3)

<img src="/assets/images/beta2-performance/bandwidth_light.svg#gh-light-mode-only" alt="Runtime vs upload bandwidth (native, TLS 1.2 vs TLS 1.3)" />
<img src="/assets/images/beta2-performance/bandwidth_dark.svg#gh-dark-mode-only" alt="Runtime vs upload bandwidth (native, TLS 1.2 vs TLS 1.3)" />

<small style={{ display: 'block', fontSize: '0.7rem', lineHeight: 1.5, opacity: 0.75 }}>

*Benchmark parameters: native builds, TLS 1.2 vs TLS 1.3, latency = 25 ms, request = 1 KB, response = 2 KB.*

*WASM builds are omitted for clarity: in this sweep they are roughly a fixed **~0.7–1.0 s** slower than native for MPC and **~0.6–0.8 s** slower for proxy.*

</small>

Compared to the previous release (beta.1), Beta.2 MPC speedups start at around 5% on bandwidth-constrained connections and grow to roughly 15–20% once bandwidth is no longer the bottleneck, with WASM builds reaching the higher end.

### Network latency (native, TLS 1.2 vs TLS 1.3)

<img src="/assets/images/beta2-performance/latency_light.svg#gh-light-mode-only" alt="Runtime vs network latency (native, TLS 1.2 vs TLS 1.3)" />
<img src="/assets/images/beta2-performance/latency_dark.svg#gh-dark-mode-only" alt="Runtime vs network latency (native, TLS 1.2 vs TLS 1.3)" />

<small style={{ display: 'block', fontSize: '0.7rem', lineHeight: 1.5, opacity: 0.75 }}>

*Benchmark parameters: native builds, TLS 1.2 vs TLS 1.3, bandwidth = 100 Mbps, request = 1 KB, response = 2 KB.*

*WASM builds are omitted for clarity: in this sweep they are roughly **~0.5–1.3 s** slower than native for MPC and **~0.2–0.8 s** slower for proxy.*

</small>

Beta.2 delivers a targeted reduction in MPC overhead over beta.1 — roughly 5% less traffic, faster preprocessing, and ~10–15 fewer serialized round trips — so gains start around 5% on bandwidth-constrained links and grow to ~15–20% once bandwidth is no longer the bottleneck.

### Response size (native vs WASM, TLS 1.2)

<img src="/assets/images/beta2-performance/download_light.svg#gh-light-mode-only" alt="Runtime vs response size (native vs WASM, TLS 1.2)" />
<img src="/assets/images/beta2-performance/download_dark.svg#gh-dark-mode-only" alt="Runtime vs response size (native vs WASM, TLS 1.2)" />

<small style={{ display: 'block', fontSize: '0.7rem', lineHeight: 1.5, opacity: 0.75 }}>

*Benchmark parameters: native and WASM builds, TLS 1.2, bandwidth = 100 Mbps, latency = 25 ms, request = 1 KB.*

*TLS 1.3 is omitted: response-size results are effectively identical to TLS 1.2. The browser-native gap grows with response size: roughly **~0.7→10.5 s** for MPC and **~0.4→9.8 s** for proxy.*

</small>

Across the full 1–100 KB response-size sweep, Beta.2 shifts the runtime curve down consistently for both native and WASM builds in MPC and proxy modes, typically by ~5–15%, without changing the shape of the curve — native still scales better with payload size, so the WASM-to-native ratio continues to grow from ~1.2–1.4× at 1 KB to ~2.2–2.7× at 100 KB.

---

## Benchmark details

- **Hardware:** AWS `c8i.xlarge` (Intel Xeon 6975P-C, 4 vCPU / 7.6 GiB), Debian 13.
- **Samples:** 10 measured samples per point, plus 3 warmup samples that are excluded from every statistic.
- **Deferred decryption:** enabled for MPC runs.
- **Reproducibility:** Raw data, summaries, and benchmarking harness available in our [GitHub repository](https://github.com/tlsnotary/website/tree/master/blog/2026-12-31-beta2-performance/data).
