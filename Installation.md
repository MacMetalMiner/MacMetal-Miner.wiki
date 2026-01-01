# Installation

## Prerequisites

Before installing MacMetal Miner, ensure you have:

1. **Apple Silicon Mac** (M1, M2, or M3 series)
2. **macOS 12.0 Monterey or later**
3. **Xcode Command Line Tools**

### Installing Xcode Command Line Tools

Open Terminal and run:

```bash
xcode-select --install
```

Click "Install" when prompted.

---

## MacMetal Pro Max (GUI)

### Option 1: Purchase Pre-built App

1. Purchase from [Gumroad](https://winnertakeall.gumroad.com/l/bitcoin)
2. Download the .app bundle
3. Move to Applications folder
4. Right-click → Open (first time only, to bypass Gatekeeper)

### Option 2: Build from Source

```bash
git clone https://github.com/MacMetalMiner/MacMetal-Miner.git
cd MacMetal-Miner
./BUILD.command
```

---

## MacMetal CLI

### Download and Build

```bash
git clone https://github.com/MacMetalMiner/MacMetal-Miner.git
cd MacMetal-Miner
./build.sh
```

### Verify Installation

```bash
./MacMetalCLI --test
```

You should see:
```
╔═══════════════════════════════════════════════════════════════════╗
║  ✅ ALL TESTS PASSED - GPU MINER VERIFIED WORKING                 ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Ayedex Pool (Optional)

For true solo mining, install the Ayedex Pool:

### Prerequisites

- **Bitcoin Core** (fully synced, ~600GB)

### Install Bitcoin Core

1. Download from [bitcoin.org](https://bitcoin.org/en/download)
2. Install and run
3. Wait for full sync (may take several days)

### Configure Bitcoin Core

Edit `~/Library/Application Support/Bitcoin/bitcoin.conf`:

```ini
server=1
rpcuser=ayedex
rpcpassword=YourSecurePassword
rpcallowip=127.0.0.1
rpcbind=127.0.0.1
```

### Build Ayedex Pool

```bash
cd AyedexPool
./build.sh
```

---

## Verify GPU Detection

After installation, verify your GPU is detected:

```bash
./MacMetalCLI --test
```

Look for:
```
[TEST] ✓ GPU: Apple M3 Pro
```

If you see "No Metal device found", your Mac doesn't have a compatible GPU.

---

## Next Steps

- [[Quick Start Guide]]
- [[Connecting to a Pool]]
- [[Pool Configuration]]
