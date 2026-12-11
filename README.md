# ExerMiner 2.7.0 — Vela GPU miner (Proof-of-Inference, Fork-M / payload v4)

ExerMiner mines **Vela** on NVIDIA GPUs through a stratum pool (vela.suprnova.cc). It runs the integer sd-turbo model
of Vela's Proof-of-Inference and produces bit-exact results (x0, R and all 9,415 leaves match the official reference).
Every GPU runs a self-test against golden results at start and on any sign of wrong results.

## Dev fee: 3.5%

- **ExerMiner keeps 3.5% of mining time as a dev fee.** It is the same for everyone and cannot be turned off.
- How it works: once per hour the miner mines for **126 seconds** (3600 s x 3.5%) on `vela.suprnova.cc:7601` (the
  public pool port) to the developer's address `vela1qv2pssjlcgmyq0vz8j35q8su5np9zt08t7vsyw5`, then switches back to
  your pool. Time spent connecting is not charged to you.


## tested cards
Measured with 2.6.0 (2.7.0 has the same engine), one card at a time, stock clocks: RTX 3070 **27.3 inf/s** (~173 W),
RTX 3080 **38.6 inf/s** (~318 W). These are gross rates; the dev fee takes 3.5% of the time.

The OC on Hiveos
3070 core lock at 1800-1850, core offset 200 and mem offset 1650-1700
3080 - core 1725 core offset  120+  mem offset 1650

for who want run at low powar setup just lower the core lock down two 1250-1400 for 30xx series 

### HiveOS fligheet

1. Flight sheet -> Coin `VELA` (or any), Wallet = your Vela address, Pool = `vela.suprnova.cc:7601`
   (configure in miner).
2. Miner: **Custom** -> Setup Miner Config:
   - Miner name: `ExerMiner`
   - Installation URL: the `ExerMiner-2.7.0.tar.gz` link of this release
   - Hash algorithm: `vela`
   - Wallet and worker template: `%WAL%.%WORKER_NAME%`
   - Pool URL: `vela.suprnova.cc:7601`

The HiveOS dashboard shows the rate per card (as `H`), accepted / rejected shares, temperatures and fans.

### Linux

```bash
tar xzf ExerMiner-2.7.0-linux-x86_64.tar.gz
cd ExerMiner-2.7.0-linux-x86_64
./start.sh -o vela.suprnova.cc:7601 -u <your vela address>.<worker>
```
- The model is downloaded once into `./models` and checked at every start (`MODEL_DIR=...` to keep it elsewhere).
- More options: `./exerminer --help` (for example `--devices 0,1`, `--batch`, `--lanes`, `--tls`, `--api-port`).




### windows 
soon.....
