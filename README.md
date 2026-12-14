# ExerMiner 2.7.1 — Vela GPU miner (Proof-of-Inference, Fork-M / payload v4)

ExerMiner mines **Vela** on NVIDIA GPUs through a stratum pool (vela.suprnova.cc). It runs the integer sd-turbo model
of Vela's Proof-of-Inference and produces bit-exact results (x0, R and all 9,415 leaves match the official reference).
Every GPU runs a self-test against golden results at start and on any sign of wrong results.



## tested cards
Measured with 2.6.0 (2.7.1 has the same engine), one card at a time, stock clocks: RTX 3070 **27.3 inf/s** (~173 W),
RTX 3080 **38.6 inf/s** (~318 W). These are gross rates; the dev fee takes 3.5% of the time.

The OC on Hiveos
3070 core lock at 1800-1850, core offset 200 and mem offset 1650-1700
3080 - core 1725 core offset  120+  mem offset 1650

for who want run at low powar setup just lower the core lock down two 1250-1400 for 30xx series 

```bash

GPU  Card      inf/s  Temp  Fan  Power  Core   Mem  A/R/S       inf/J
0    3080      38.30   59C   0%   319W  1695 10076  8/0/0       0.120
1    3070      26.99   67C  90%   212W  1800  7626  1/0/0       0.127
2    3070      26.96   61C  90%   214W  1800  7626  2/0/0       0.126
3    3070      27.26   63C  90%   198W  1800  7626  7/0/0       0.138
4    3070      27.15   55C  60%   204W  1800  7626  11/0/0      0.133
5    3070      27.29   58C  62%   193W  1800  7626  3/0/0       0.141
TOTAL          173.9             1340W              32/0/0      0.130   up 6m
```



### HiveOS fligheet

1. Flight sheet -> Coin `VELA` (or any), Wallet = your Vela address, Pool = `vela.suprnova.cc:7601`
   (configure in miner).
2. Miner: **Custom** -> Setup Miner Config:
   - Miner name: `ExerMiner`
   - Installation URL: the `https://github.com/Exerlife/ExerMiner-releases/releases/download/v2.7.1/ExerMiner-2.7.1.tar.gz` or link of last release
   - Hash algorithm: `vela`
   - Wallet and worker template: `%WAL%.%WORKER_NAME%`
   - Pool URL: `vela.suprnova.cc:7601`

   or the command ready to paste in hiveos
   
   <img width="1177" height="326" alt="image" src="https://github.com/user-attachments/assets/85545ba2-11a2-4606-946f-7949ae7ddf67" />
The command is 
```bash
{"isFavorite":false,"items":[{"coin":"VELA","pool_ssl":false,"wal_id":11209188,"dpool_ssl":false,"miner":"custom","miner_alt":"ExerMiner","miner_config":{"url":"vela.suprnova.cc:7601","algo":"vela","pass":"x","miner":"ExerMiner","template":"%WAL%.%WORKER_NAME%","install_url":"https://github.com/Exerlife/ExerMiner-releases/releases/download/v2.7.1/ExerMiner-2.7.1.tar.gz"},"pool_geo":[]}]}
```


### Linux

```bash
tar xzf ExerMiner-2.7.1-linux-x86_64.tar.gz
cd ExerMiner-2.7.1-linux-x86_64
./start.sh -o vela.suprnova.cc:7601 -u <your vela address>.<worker>
```
- The model is downloaded once into `./models` and checked at every start (`MODEL_DIR=...` to keep it elsewhere).
- More options: `./exerminer --help` (for example `--devices 0,1`, `--batch`, `--lanes`, `--tls`, `--api-port`).

## Model files

The miner downloads both files automatically on the first start (from the official Hugging Face links below) and
checks each one against its SHA-256 before use. To download them yourself, put them in the `models/` folder
(Linux: next to `start.sh`; HiveOS: `/hive/miners/custom/exerminer-models`) or in the folder given by `MODEL_DIR`.

- `sd-turbo-int.poisd`
  https://huggingface.co/velaresearch/vela-sd-turbo-int-v2/resolve/main/sd-turbo-int.poisd
  sha256: `ba38ab96b3398e22ea631d8a457350f91833e57463199d063663308513651f36`
- `sd-turbo-int.vir`
  https://huggingface.co/velaresearch/vela-sd-turbo-int-v2-vir/resolve/main/sd-turbo-int.vir
  sha256: `80c548386b613378cd6377319e28c38e8881487551ea6606611ed189381ddf17`

The model files are not attached to the releases: only the official Hugging Face links.



links

https://github.com/Exerlife/ExerMiner-releases/releases/download/v2.7.1/ExerMiner-2.7.1-linux-x86_64.tar.gz - linx
https://github.com/Exerlife/ExerMiner-releases/releases/download/v2.7.1/ExerMiner-2.7.1.tar.gz - hiveos 
### windows 
soon.....


## Dev fee: 3.5%

- **ExerMiner keeps 3.5% of mining time as a dev fee.** It is the same for everyone and cannot be turned off.
- How it works: once per hour the miner mines for **126 seconds** (3600 s x 3.5%) on `vela.suprnova.cc:7601` (the
  public pool port) to the developer's address `vela1qv2pssjlcgmyq0vz8j35q8su5np9zt08t7vsyw5`, then switches back to
  your pool. Time spent connecting is not charged to you.


  discrod id for any ask 244522801573265409
