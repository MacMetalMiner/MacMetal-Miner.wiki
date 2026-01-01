# Ayedex Pool

Self-hosted solo Bitcoin mining pool for MacMetal Miner.

---

## Overview

Ayedex Pool is a lightweight Stratum mining pool server that runs on your Mac. It connects to Bitcoin Core and allows true solo mining with zero fees.

### Why Use Ayedex Pool?

| Feature | Public Pools | Ayedex Pool |
|---------|--------------|-------------|
| Fee | 0-2% | **0%** |
| Trust | Required | **None** |
| Privacy | Pool sees your address | **Local only** |
| Control | None | **Complete** |
| Block submission | Pool submits | **You submit** |

---

## Requirements

- **macOS 12+** (Monterey or later)
- **Bitcoin Core** (fully synced)
- **~600 GB** disk space for blockchain
- **8+ GB RAM** recommended

---

## Setup Guide

### Step 1: Install Bitcoin Core

1. Download from [bitcoin.org](https://bitcoin.org/en/download)
2. Install and launch
3. Wait for initial sync (3-7 days depending on hardware)

### Step 2: Configure Bitcoin Core

Create/edit `~/Library/Application Support/Bitcoin/bitcoin.conf`:

```ini
# Enable RPC server
server=1

# RPC credentials (change the password!)
rpcuser=ayedex
rpcpassword=YourSecurePasswordHere

# Allow local connections only
rpcallowip=127.0.0.1
rpcbind=127.0.0.1

# Optional: Reduce memory usage
dbcache=450
maxmempool=300
```

**Restart Bitcoin Core** after saving.

### Step 3: Verify Bitcoin Core

Open Terminal and test:

```bash
bitcoin-cli -rpcuser=ayedex -rpcpassword=YourSecurePasswordHere getblockchaininfo
```

You should see blockchain info. Check that `verificationprogress` is `1.0` (fully synced).

### Step 4: Build Ayedex Pool

```bash
cd AyedexPool
./build.sh
```

### Step 5: Run Ayedex Pool

```bash
./AyedexPool bc1qYourBitcoinAddress \
    --rpc-user ayedex \
    --rpc-pass 'YourSecurePasswordHere' \
    --start-diff 0.001
```

### Step 6: Connect Miner

**GUI:**
```
Server: 127.0.0.1
Port: 3333
```

**CLI:**
```bash
./MacMetalCLI bc1qYourBitcoinAddress --pool 127.0.0.1:3333
```

---

## Command Line Options

```bash
./AyedexPool <bitcoin_address> [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--port` | 3333 | Stratum server port |
| `--rpc-host` | 127.0.0.1 | Bitcoin Core RPC host |
| `--rpc-port` | 8332 | Bitcoin Core RPC port |
| `--rpc-user` | (required) | RPC username |
| `--rpc-pass` | (required) | RPC password |
| `--start-diff` | 1.0 | Starting difficulty |
| `--min-diff` | 0.0001 | Minimum difficulty |

---

## Architecture

```
┌─────────────────────┐
│  MacMetal Miner     │
│  (350+ MH/s)        │
└─────────┬───────────┘
          │ Stratum (TCP:3333)
          ▼
┌─────────────────────┐
│  Ayedex Pool        │
│  ├── Stratum Server │
│  ├── Vardiff        │
│  └── Job Manager    │
└─────────┬───────────┘
          │ JSON-RPC (TCP:8332)
          ▼
┌─────────────────────┐
│  Bitcoin Core       │
│  ├── Blockchain     │
│  ├── Mempool        │
│  └── P2P Network    │
└─────────────────────┘
```

---

## How It Works

### Block Template Flow

1. **Ayedex Pool** calls `getblocktemplate` on Bitcoin Core
2. **Bitcoin Core** returns pending transactions and block data
3. **Pool** constructs coinbase transaction with your address
4. **Pool** calculates merkle root
5. **Pool** sends work to miners via Stratum

### Mining Flow

1. **Miner** receives job from pool
2. **Miner** hashes billions of nonces
3. **Miner** submits shares meeting pool difficulty
4. **Pool** validates shares

### Block Found Flow

1. **Miner** finds hash meeting network difficulty
2. **Pool** detects valid block
3. **Pool** calls `submitblock` on Bitcoin Core
4. **Bitcoin Core** broadcasts to network
5. **You receive 3.125+ BTC!**

---

## Difficulty Settings

For a single 350 MH/s miner:

| Start Diff | Shares/sec | Use Case |
|------------|------------|----------|
| 0.0001 | ~40/sec | Testing |
| 0.001 | ~4/sec | Normal |
| 0.01 | ~0.4/sec | Low bandwidth |
| 0.1 | ~0.04/sec | Multiple miners |

The pool automatically adjusts difficulty (vardiff) based on share rate.

---

## Multiple Miners

Ayedex Pool supports multiple connected miners:

```
┌─────────────┐
│  Miner 1    │───┐
│  (350 MH/s) │   │
└─────────────┘   │     ┌─────────────┐
                  ├────>│ Ayedex Pool │
┌─────────────┐   │     └─────────────┘
│  Miner 2    │───┤
│  (350 MH/s) │   │
└─────────────┘   │
                  │
┌─────────────┐   │
│  Miner 3    │───┘
│  (350 MH/s) │
└─────────────┘
```

Combined hashrate: 1.05 GH/s

---

## Monitoring

### Pool Display

The pool shows real-time stats:

```
┌─ POOL STATUS ─────────────────────────────────────────┐
│    Uptime:             00:45:32                       │
│    Workers Connected:  2                              │
│    Pool Hashrate:      704.56 MH/s                    │
│    Shares/sec:         8.4                            │
└───────────────────────────────────────────────────────┘

┌─ SHARE STATISTICS ────────────────────────────────────┐
│    Submitted:          22847                          │
│    Accepted:           22847                          │
│    Rejected:           0                              │
│    Accept Rate:        100.0%                         │
└───────────────────────────────────────────────────────┘

┌─ NETWORK ─────────────────────────────────────────────┐
│    Block Height:       930410                         │
│    Network Diff:       148.26T                        │
│    Blocks Found:       0                              │
└───────────────────────────────────────────────────────┘
```

---

## Troubleshooting

### "Failed to connect to Bitcoin Core"

1. Ensure Bitcoin Core is running
2. Verify RPC credentials in bitcoin.conf
3. Check Bitcoin Core is listening:
   ```bash
   lsof -i :8332
   ```

### "getblocktemplate failed"

Bitcoin Core isn't fully synced. Check progress:
```bash
bitcoin-cli getblockchaininfo | grep verificationprogress
```

### No miners connecting

1. Verify pool is running
2. Check port 3333 is open:
   ```bash
   lsof -i :3333
   ```
3. Try connecting with telnet:
   ```bash
   telnet 127.0.0.1 3333
   ```

---

## Security Notes

- **Never expose RPC to internet** - Keep `rpcallowip=127.0.0.1`
- **Use strong RPC password** - Attackers could steal funds
- **Firewall port 3333** - Only allow local connections
- **Backup wallet** - If you find a block, have your wallet backed up!

---

## See Also

- [[Installation]]
- [[Quick Start Guide]]
- [[How Bitcoin Mining Works]]
