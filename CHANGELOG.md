# Changelog

## [1.0.0] - 2026-12-12

### Initial Public Release
- Clean-room multi-GPU NVIDIA CUDA miner for **NEB (NebHash v2 Combined Ticket, post-block 30420)** covering both Kepler (Slot 0) and TESS (Slot 1).
- Dual-stream pipelined CUDA engine overlapping Stage-1 branchless 1-bit SMEM bitmap filtering with Stage-2 grid-stride evaluation across double-buffered survivor queues (zero CPU–GPU sync stalls between stages).
- Low VRAM footprint: `~3.4–5.1 GB` in default D3 mode (fits 6 GB and 8 GB GPUs) with automatic fallback to D2 mode (`~1.7 GB`) on 4 GB GPUs.
- Per-slot incremental model rebuilds (~0.4s Slot 0 / ~1.0s Slot 1) with shared multi-GPU host gradient cache.
- Automatic dual-protocol Stratum support:
  - `neb-pool/1` (2Miners, VeinPool, AethelBlock)
  - `stratum-v1-neb` with base64 model decoding and `mining.set_difficulty` (HeroMiners)
- 100% CPU official-reference share verification before every `mining.submit` (`0` invalid submits).
- Portable Linux x86_64 multi-arch CUDA fatbin (`sm_75, sm_80, sm_86, sm_89, sm_90, sm_100, sm_120 + PTX`) with statically linked `cudart` and dynamic NVML (`dlopen`) — zero CUDA Toolkit runtime dependency.
- Built-in `--benchmark` mode (live mainnet model evaluation with zero share submission).
- Local HTTP JSON stats API (`--api-port 4067`) and HiveOS Custom Miner bundle (`h-manifest.conf`, `h-config.sh`, `h-run.sh`, `h-stats.sh`).
- Transparent 2.0% dev fee (12s every 600s on a dedicated session reusing cached VRAM tables — 0 ms rebuild overhead).
