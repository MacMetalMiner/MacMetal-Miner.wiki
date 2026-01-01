# Glossary

Bitcoin mining terminology explained.

---

## A

### ASIC
**Application-Specific Integrated Circuit.** Custom hardware built specifically for Bitcoin mining. Modern ASICs achieve 100+ TH/s, millions of times faster than GPUs.

### Address
A Bitcoin address where mining rewards are sent. Example: `bc1q2xh89ghtpxya8hj34vulfvx3ckl6rf00umayjt`

---

## B

### Block
A collection of Bitcoin transactions bundled together. New blocks are added every ~10 minutes.

### Block Header
The 80-byte summary of a block containing: version, previous block hash, merkle root, timestamp, difficulty bits, and nonce.

### Block Height
The number of blocks from the genesis block. Block height 930,000 means 930,000 blocks have been mined.

### Block Reward
The Bitcoin earned for mining a block. Currently 3.125 BTC (after 2024 halving) plus transaction fees.

### Block Template
Data from Bitcoin Core/pool containing everything needed to construct a new block.

---

## C

### Coinbase Transaction
The first transaction in every block. It creates new Bitcoin and pays the miner. This is where your Bitcoin address appears.

### Confirmation
When a transaction is included in a block. More confirmations = more secure. Block rewards require 100 confirmations.

---

## D

### Difficulty
A measure of how hard it is to find a valid block. Adjusts every 2016 blocks (~2 weeks) to maintain 10-minute block times.

### Double SHA256 (SHA256d)
Bitcoin's hashing algorithm. The block header is hashed twice with SHA256: `SHA256(SHA256(data))`

---

## E

### Extranonce
Additional nonce space provided by pools. When the 4-byte nonce is exhausted, extranonce gives more combinations to try.

### Extranonce1
Pool-assigned portion of the extranonce. Unique to each worker.

### Extranonce2
Miner-controlled portion of the extranonce. Incremented when nonce space is exhausted.

---

## G

### GPU (Graphics Processing Unit)
Graphics card used for mining. Apple Silicon's integrated GPU achieves 200-400 MH/s on Bitcoin.

### GH/s (Gigahashes per second)
1 billion hashes per second. Modern GPUs achieve 0.2-0.4 GH/s on Bitcoin.

---

## H

### Hash
A fixed-size output from a hash function. Bitcoin block hashes are 256 bits (64 hex characters).

### Hashrate
Mining speed measured in hashes per second. MacMetal achieves ~350 MH/s on M3 Pro.

### Halving
Every 210,000 blocks (~4 years), the block reward halves. Started at 50 BTC (2009), now 3.125 BTC (2024).

---

## J

### Job
Work assigned by a pool to a miner. Contains all data needed to construct and hash block headers.

---

## L

### Leading Zeros
The number of zero bits at the start of a hash. More leading zeros = harder to find = higher difficulty.

---

## M

### Merkle Root
A 32-byte hash summarizing all transactions in a block. Part of the block header.

### Metal
Apple's GPU programming framework. MacMetal uses Metal shaders for SHA256d computation.

### MH/s (Megahashes per second)
1 million hashes per second. MacMetal Pro Max achieves 200-400 MH/s.

### Mining
The process of finding valid block hashes to secure the Bitcoin network and earn rewards.

### Mining Pool
A service that coordinates multiple miners. Shares the block reward proportionally based on contributed work.

---

## N

### Network Difficulty
The current difficulty of the Bitcoin network. As of 2025, approximately 148 trillion.

### Network Hashrate
Total mining power of all miners combined. Currently ~700 EH/s (700 quintillion hashes per second).

### Nonce
A 32-bit number in the block header that miners iterate to find valid hashes. Range: 0 to 4,294,967,295.

---

## P

### Pool Difficulty
Difficulty threshold for shares accepted by a pool. Lower than network difficulty.

### Proof of Work (PoW)
The consensus mechanism requiring miners to prove computational work to add blocks.

---

## R

### Rejected Share
A share that the pool didn't accept. Causes: stale, invalid, duplicate.

### RPC (Remote Procedure Call)
Protocol for communicating with Bitcoin Core. Ayedex Pool uses RPC to get block templates.

---

## S

### Satoshi
The smallest Bitcoin unit. 1 BTC = 100,000,000 satoshis.

### SegWit (Segregated Witness)
A Bitcoin upgrade that improved efficiency. SegWit addresses start with `bc1q`.

### SHA256
Secure Hash Algorithm 256-bit. Bitcoin uses double SHA256 (SHA256d).

### Share
A proof of work meeting pool difficulty. Evidence that a miner is working.

### Solo Mining
Mining without joining a pool. You get the entire block reward but finding blocks is extremely rare.

### Stale Share
A share submitted after a new block was found. The work is no longer relevant.

### Stratum Protocol
Communication protocol between miners and pools. Transmits jobs, shares, and difficulty updates.

---

## T

### Target
A 256-bit number that valid block hashes must be less than. Lower target = higher difficulty.

### TH/s (Terahashes per second)
1 trillion hashes per second. ASIC miners achieve 100+ TH/s.

### Transaction Fee
Fee paid by transaction senders. Collected by the miner who includes the transaction in a block.

---

## V

### Vardiff (Variable Difficulty)
Automatic difficulty adjustment by pools. Keeps share submission rate optimal for each miner's hashrate.

---

## W

### Wallet
Software or hardware that stores Bitcoin private keys. Required to spend Bitcoin.

### Worker
A name identifying a specific miner connecting to a pool. Example: `address.worker1`

---

## Units Reference

| Unit | Value |
|------|-------|
| 1 KH/s | 1,000 H/s |
| 1 MH/s | 1,000,000 H/s |
| 1 GH/s | 1,000,000,000 H/s |
| 1 TH/s | 1,000,000,000,000 H/s |
| 1 PH/s | 1,000,000,000,000,000 H/s |
| 1 EH/s | 1,000,000,000,000,000,000 H/s |

---

## See Also

- [[How Bitcoin Mining Works]]
- [[SHA256d Algorithm]]
- [[Stratum Protocol]]
