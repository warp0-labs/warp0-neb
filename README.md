# warp0-neb — High-Performance NVIDIA CUDA Miner for NEB (by warp0)

`warp0-neb` is a clean-room, multi-GPU NVIDIA CUDA miner by **warp0** for **Neural Engine Byte (`NEB`)** post-30420 combined tickets (`Kepler + TESS` slots).

### Key Highlights
- **3.68×–4.5× faster than `suprminer v1.9.88`** on RTX 5090 (see verified live mainnet results below).
- **Low VRAM (~3.4–5.1 GB in D3 mode, ~1.7 GB in D2 mode)** vs `suprminer`'s ~9.0 GB — runs at full D3 speed on **6 GB, 8 GB, 12 GB, 16 GB, 24 GB, and 32 GB** GPUs, with automatic fallback to low-VRAM D2 mode on 4 GB cards.
- **Dual-stream pipelined CUDA engine**: overlaps Stage-1 branchless 1-bit SMEM bitmap filtering with Stage-2 grid-stride evaluation across double-buffered survivor queues with zero CPU–GPU sync stalls between stages.
- **Universal Pool Support**: auto-detects both **`neb-pool/1`** (`veinpool.fr`, `neb.2miners.com`, `neb-pool.aethelblock.com`) and **`stratum-v1-neb`** (`herominers.com`).
- **100% Reference Share Verification**: every GPU hit is checked on CPU against the official NEB C reference (`neb2_share_eval_slot` + `neb_combined_ticket`) before `mining.submit`.
- **Zero CUDA Toolkit Dependency**: statically linked `cudart`, dynamic NVML (`dlopen`), portable Linux x86_64 multi-arch fatbin (`sm_75` through `sm_120` + PTX).
- **HiveOS Ready**: ships with `h-manifest.conf`, `h-config.sh`, `h-run.sh`, `h-stats.sh`, and local HTTP JSON API (`--api-port 4067`).
- **Dev Fee**: transparent **2.0%** (12s every 600s on a dedicated Stratum session reusing already-cached VRAM tables — **0 ms** table rebuild overhead).

---

## Live Benchmark vs `suprminer v1.9.88` (RTX 5090, ~400–414W Cap, Mainnet Combined Ticket)

Measured live on NEB mainnet (`veinpool.fr:3970`, `neb.2miners.com:9494`, `de.neb.herominers.com:1120`, post-30420 Kepler + TESS combined ticket):

| Miner | Hashrate (Effective) | VRAM Used | Power | Efficiency | Speedup |
|---|---:|---:|---:|---:|---:|
| `suprminer v1.9.88` | 277.1 MH/s avg (309.7 MH/s peak) | 9,007 MiB | 400 W | 0.69 MH/W | 1.00× |
| **`warp0-neb v1.0.0` (D3, live `A0=4589`)** | **1,020 MH/s (1.02 GH/s)** | **5,166 MiB** | **413 W** | **2.47 MH/W** | **3.68×** |
| **`warp0-neb v1.0.0` (D2, low-VRAM `A0=4707`)** | **739 MH/s** | **1,764 MiB** | **414 W** | **1.79 MH/W** | **2.67×** |

*Note:* Effective hashrate scales dynamically with mainnet model sparsity (`A0` active Kepler samples): at `A0 ≈ 4,322` (`67.8%` sparse), `warp0-neb` exceeds **1.25–1.40 GH/s** at 400W (and **~1.55–1.75 GH/s** at stock 575W).

### Live Pool Verification (`RTX 5090`, 50/50 Accepted, 0% Rejects, 0 HW Errors)
- **VeinPool (`veinpool.fr:3970`, `neb-pool/1`):** `18/18` user shares + `5/5` dev-fee shares accepted (`0` rejected, `0` stale, live block transition verified).
- **2Miners (`neb.2miners.com:9494`, `neb-pool/1`):** `3/3` shares accepted (`diff 4.29G`, `76 ms`).
- **HeroMiners (`de.neb.herominers.com:1120`, `stratum-v1-neb`):** `24/24` shares accepted (`diff 1.00G`, `73 ms`).

---

## Quick Start (Linux)

### 1. Download Official NEB Dataset
```bash
curl -sSL -o neb-datasets.zip https://github.com/SilasEigen/neb/releases/download/v1.0.14/neb-datasets.zip
unzip -o neb-datasets.zip
```

### 2. Start Mining

**2Miners (`neb-pool/1`):**
```bash
./warp0-neb -o neb.2miners.com:9494 -u neb1YOUR_WALLET.rig0 --dataset neb-datasets.bin
```

**VeinPool (`neb-pool/1`):**
```bash
./warp0-neb -o veinpool.fr:3970 -u neb1YOUR_WALLET.rig0 --dataset neb-datasets.bin
```

**HeroMiners (`stratum-v1-neb`):**
```bash
./warp0-neb -o de.neb.herominers.com:1120 -u neb1YOUR_WALLET.rig0 --dataset neb-datasets.bin
```

**Live-Model Benchmark (no share submission):**
```bash
./warp0-neb --benchmark 20 --dataset neb-datasets.bin
```

---

## CLI Options

| Flag | Description | Default |
|---|---|---|
| `-o, --url <host:port>` | Pool Stratum endpoint (`stratum+tcp://` optional) | required |
| `-u, --user <wallet[.worker]>` | Mainnet `neb1...` address (optional `.worker`) | required |
| `-w, --worker <name>` | Worker name (if not appended to `-u`) | none |
| `-p, --pass <pass>` | Pool password | `x` |
| `--dataset <path>` | Path to `neb-datasets.bin` | `./neb-datasets.bin` |
| `-d, --devices <0,1,...>` | Comma-separated CUDA GPU IDs | all GPUs |
| `--mode <auto\|d3\|d2>` | Table mode (`d3` ~3.4–5.1 GB, `d2` ~1.7 GB) | `auto` |
| `--api-port <port>` | HTTP JSON stats API port (`0` disables) | `4067` |
| `--api-bind <ip>` | HTTP API bind address | `127.0.0.1` |
| `--stat-interval <sec>` | Console summary interval | `15` |
| `--benchmark [sec]` | Live-model throughput test (no submits) | `20` |
| `--no-color` | Disable ANSI terminal colors | auto |

---

## HiveOS Custom Miner Setup

1. In HiveOS Flight Sheet → Miner → **Custom** → **Setup Miner Config**:
   - **Miner name:** `warp0-neb`
   - **Installation URL:** `https://github.com/warp0-labs/warp0-neb/releases/download/v1.0.0/warp0-neb-v1.0.0-linux-x86_64.tar.gz`
   - **Hash algorithm:** `nebhash`
   - **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
   - **Pool URL:** `neb.2miners.com:9494` (or `veinpool.fr:3970` / `de.neb.herominers.com:1120`)
   - **Extra config arguments:** *(optional, e.g. `--mode auto`)*
2. `h-run.sh` automatically downloads `neb-datasets.bin` on first launch if missing.

---

## Verification

- **SHA-256 (`warp0-neb-v1.0.0-linux-x86_64.tar.gz`):** `5e713bb6ad35cb4e54af17c606a484727fc54c116d0132245478d4c33c974970`
- **VirusTotal:** [Scan report](https://www.virustotal.com/gui/file/5e713bb6ad35cb4e54af17c606a484727fc54c116d0132245478d4c33c974970) *(clean — only 1 generic miner PUA flag from Dr.Web, 0 malware detections)*
