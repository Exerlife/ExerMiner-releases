# ExerMiner 2.7.0 — Vela GPU miner (Proof-of-Inference, Fork-M / payload v4)

ExerMiner mines **Vela** on NVIDIA GPUs through a stratum pool (vela.suprnova.cc). It runs the integer sd-turbo model
of Vela's Proof-of-Inference and produces bit-exact results (x0, R and all 9,415 leaves match the official reference).
Every GPU runs a self-test against golden results at start and on any sign of wrong results.

This is a closed-source build: stripped binaries, no source code. It is not packed or obfuscated.

## Dev fee: 3.5%

- **ExerMiner keeps 3.5% of mining time as a dev fee.** It is the same for everyone and cannot be turned off.
- How it works: once per hour the miner mines for **126 seconds** (3600 s x 3.5%) on `vela.suprnova.cc:7601` (the
  public pool port) to the developer's address `vela1qv2pssjlcgmyq0vz8j35q8su5np9zt08t7vsyw5`, then switches back to
  your pool. Time spent connecting is not charged to you.
- The miner prints the fee at every start, and `dev fee start on suprnova <address>` / `dev fee done` around each
  window. The local API (`http://127.0.0.1:<api port>/summary`, field `devfee`) shows the measured share.
- If suprnova cannot be reached, the window mines on your own pool with the developer's address. A binary whose fee
  settings were edited refuses to start.

## Supported cards

| | |
|---|---|
| GPUs | NVIDIA **GeForce RTX 30-series (Ampere, sm_86) with 8 GB or more**. Tested: RTX 3070 8 GB, RTX 3080 10 GB. Other RTX 30 cards with >= 8 GB (3060 12 GB, 3060 Ti, 3070 Ti, 3080 12 GB / Ti, 3090 / Ti) and Ampere workstation cards (A2000 12 GB, A4000, A4500, A5000, A6000) use the same code but were not tested. |
| Not supported in 2.7.0 | RTX 20-series and older, RTX 40-series (Ada), RTX 50-series (Blackwell), datacenter cards (A100, H100), cards with less than 8 GB. |
| Driver | NVIDIA driver for CUDA 13 (R580 or newer; tested with 595.84). The CUDA runtime is included. |
| OS | HiveOS, or any x86_64 Linux with that driver. Windows: not in this release. |
| Host | 8 GB RAM is enough (the model is loaded one GPU at a time). Any x86_64 CPU (no AVX needed). About 2.5 GB of disk for the model. |

Measured with 2.6.0 (2.7.0 has the same engine), one card at a time, stock clocks: RTX 3070 **26.3 inf/s** (~173 W),
RTX 3080 **38.1 inf/s** (~318 W). These are gross rates; the dev fee takes 3.5% of the time.

## Install

### HiveOS

1. Flight sheet -> Coin `VELA` (or any), Wallet = your Vela address, Pool = `vela.suprnova.cc:7601`
   (configure in miner).
2. Miner: **Custom** -> Setup Miner Config:
   - Miner name: `ExerMiner`
   - Installation URL: the `ExerMiner-2.7.0.tar.gz` link of this release
   - Hash algorithm: `vela`
   - Wallet and worker template: `%WAL%.%WORKER_NAME%`
   - Pool URL: `vela.suprnova.cc:7601` (TLS: `stratum+ssl://vela.suprnova.cc:7604`)
   - Extra config arguments (optional, one per line): `DEVICES=0,1,2` (nvidia-smi numbering), `BATCH=4`, `LANES=2`,
     `MODEL_DIR=/path`, or plain miner options such as `--stats-sec 60`.
3. Apply. On the first start the model (sd-turbo-int .poisd + .vir, 1.2 GB each) is downloaded to
   `/hive/miners/custom/exerminer-models` and checked against its SHA-256. A copy that already exists in
   `/hive/miners/custom/vela-model` is used read-only instead.

The HiveOS dashboard shows the rate per card (as `H`), accepted / rejected shares, temperatures and fans.

### Linux

```bash
tar xzf ExerMiner-2.7.0-linux-x86_64.tar.gz
cd ExerMiner-2.7.0-linux-x86_64
./start.sh -o vela.suprnova.cc:7601 -u <your vela address>.<worker>
```

- The model is downloaded once into `./models` and checked at every start (`MODEL_DIR=...` to keep it elsewhere).
- More options: `./exerminer --help` (for example `--devices 0,1`, `--batch`, `--lanes`, `--tls`, `--api-port`).

## Console

```
[ExerMiner] model OK  (/hive/miners/custom/exerminer-models)
GPU0  3080    model OK  selftest PASS
GPU1  3070    model OK  selftest PASS
ExerMiner 2.7.0 | pool vela.suprnova.cc:7601 | 2 GPUs | mining
dev fee 3.5% to vela1qv2pssjlcgmyq0vz8j35q8su5np9zt08t7vsyw5 on suprnova (126 s per hour, fixed)
```

- A table of the GPUs every 60 s (rate, temperature, fan, power, clocks, accepted / rejected / stale, inf/J).
- Every 5 minutes, one line with the expected VELA per day from the last 6 hours' average rate and network difficulty:
  `est. 139.0 VELA/day  (6.0h avg 131.4 inf/s, net diff 1.42M)` (gross, before pool fee).

## Files

- `exerminer`: the miner (stripped). `lib/`: the NVIDIA CUDA runtime and cuBLASLt it uses.
- `model.sh`: the model check / download. HiveOS: `h-run.sh`, `h-config.sh`, `h-stats.sh`, `h-manifest.conf`.
  Linux: `start.sh`.
- `SHA256SUMS.txt`: checksums of every file in the package. `BUILD-INFO.json`: version and build.
- `LICENSE`, `NOTICE`: ExerMiner includes code from supr-meow-vela 0.1.4 by ocminer (MIT license); the MIT notice is
  kept as that license requires. `licenses/`: NVIDIA's terms for the redistributed CUDA libraries.
- The sd-turbo model is not part of the package (Stability AI license); it is downloaded from the pool's mirror.
