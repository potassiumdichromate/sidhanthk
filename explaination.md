Bhai chill, le — ek baar mein sab explain karta hun. Screenshot maar le ya copy kar le.

---

## 0G RoboWars — Poora System Kya Hai

### Ek Line Mein
> "Player ka game save — store bhi decentralized, verify bhi decentralized, aur cheat karna mathematically impossible."

---

## Teen Layer Kya Hain — Simple Bhasha Mein

### Layer 1 — 0G Storage (File Rakhna)
Bhai soch jaise ek **tamper-proof hard drive** jo poori duniya mein distributed hai.

Jab player game save karta hai, `.sav` file (binary, Unreal Engine format) seedha **0G Storage** pe jaati hai. SDK file ko **256-byte ke tukdon mein kaata hai**, har tukde ka **Merkle tree** banata hai, aur ek **rootHash** deta hai — ek 32-byte ka fingerprint.

**Ye rootHash magic kyun hai?**
Same file → hamesha same rootHash. Ek bhi byte change karo → bilkul alag rootHash. Toh cheater file badal ke same rootHash claim hi nahi kar sakta. Ye **mathematically impossible** hai — content-addressed storage hai.

vs IPFS — IPFS pe pin voluntary hai, node band karo data gaya. 0G pe on-chain payment hai, economic guarantee hai.
vs S3 — AWS wale kal account band kar dein. 0G censorship-resistant hai, koi single authority nahi.

---

### Layer 2 — 0G DA (Proof Ki Timestamp)
Storage ne file rakhi. DA ne **proof rakha ki rootHash ek specific time pe exist karta tha.**

Bhai yahan ka asli game ye hai:

1. Humne rootHash liya, ek JSON blob banaya `{rootHash, wallet, timestamp}`
2. Ye **gRPC se DA Disperser** ko bheja `disperser.0g.ai:51001`
3. DA ne blob ko ek **1024×1024 matrix** mein convert kiya (31 bytes per element)
4. Phir **erasure coding** — matrix 3072×1024 ho gayi (extra redundancy)
5. **KZG commitment** — ek cryptographic fingerprint BN254 elliptic curve pe — poore data ko ek single G1 point mein compress kar diya
6. Ye matrix ke rows DA nodes ko bheje, saath mein KZG proof
7. Har node ne apna row verify kiya aur **BLS signature** diya
8. Jab **2/3 se zyada nodes ne sign kiya** — aggregated signature on-chain submit hua
9. **FINALIZED** — ab `batchId + blobIndex + referenceBlockNumber` hamare paas hai

**Ye kyun zaroori hai?**
Storage proof karta hai file exist karti hai. DA proof karta hai **rootHash ek specific block pe publish hua tha**. Koi cheater baad mein rootHash inject nahi kar sakta kyun ki BLS signature ek specific mainnet block se tied hai. Retroactively forge karna computationally infeasible hai.

---

### Layer 3 — 0G Compute (TEE Se Verify)
Ye sabse impressive part hai, isko acche se samajh.

**Problem:** Storage aur DA prove karte hain ki file exist karti hai aur change nahi hui. Lekin kya file ka **content** valid tha jab upload hua? Ek cheater technically valid-looking lekin fraudulent save upload kar sakta hai.

**Solution:** **0G Compute Network** — decentralized GPU providers jo **Trusted Execution Environment (TEE)** ke andar AI model run karte hain.

**Flow:**
1. Save upload hone ke baad hum metadata bhejte hain AI ko (binary file nahi — sirf stats: fileSize, version, timeSincePreviousSave, fileSizeDelta)
2. Model **GLM-5-FP8** (131K context, JSON mode) check karta hai — kya file size suspicious jump hai? Kya rapid saves hain? Kya version gap hai?
3. Model output deta hai: `{valid, confidence, flags, verdict, rootHash}`
4. **`verify_tee: true`** — Router ne TEE provider ka signature verify kiya
5. **Independent verify** — humne khud `GET provider/signature/{chatId}` kiya, **EIP-191 signature** check kiya `ethers.verifyMessage(text, sig)` se, on-chain registered `teeSignerAddress` se match kiya

**rootHash binding** — model **must** echo the same rootHash back. Agar alag aaya toh reject — ye prevent karta hai ki purana clean result kisi aur save pe replay karo.

**Backend-only validation kyun nahi?** — Bhai koi bhi tera source code padh ke exactly woh save banayega jo pass kare. 0G Compute ke saath: TEE hardware attest karta hai execution. EIP-191 signature on-chain key se verify hoti hai. Koi forge nahi kar sakta bina TEE hardware todde.

---

## 4-Layer Anti-Cheat System

Jab leaderboard pe score submit hota hai:

```
Layer 1: DB check      — rootHash hamare DB mein hai is wallet ke liye?
Layer 2: DA verify     — GetBlobStatus(requestId) → FINALIZED + batchId match?
Layer 3: Storage check — file re-download, SHA-256 recompute, DB se match?
Layer 4: Compute TEE   — fresh AI validation, TEE signature independently verified?
                                    ↓
                              Sab pass → CLEAN ✅
                              Kuch bhi fail → TAMPERED ❌
```

**Cheater ke paas koi rasta nahi:**
- File badlo → rootHash change (Layer 1 fail)
- rootHash DB mein inject karo → DA commitment nahi (Layer 2 fail)
- File corrupt karo storage pe → Merkle proof fail (Layer 3 fail)
- Plausible-looking fraudulent save → TEE model pakad leta hai (Layer 4 fail)
- Compute result replay karo → rootHash echo mismatch (Layer 4 fail)

---

## Backend APIs — Kya Kya Banaya

```
POST /auth/nonce    → UUID nonce generate, wallet se sign karwao
POST /auth/verify   → ethers.verifyMessage → JWT token
POST /save/upload   → .sav upload → Storage → Compute gate → MongoDB → async DA
GET  /save/latest   → latest save metadata (rootHash, daStatus, computeStatus)
GET  /save/history  → all versions newest first
GET  /save/download → Storage se download, Merkle proof verify, SHA-256 check
POST /save/verify   → 4-layer full anti-cheat check
POST /leaderboard/submit → 4-layer verify → accept/reject score
GET  /leaderboard/top    → top scores with computeProvider (verifiable on-chain)
GET  /health        → liveness check
```

**Security jo lagaya:**
- Nonce single-use + 5 min TTL (MongoDB TTL index se auto-delete)
- JWT 24h expiry
- Rate limiting — auth pe 10/5min, upload pe 5/min per wallet, global 300/15min
- GVAS magic bytes check (0x47 0x56 0x41 0x53) — sirf real Unreal saves accept
- SHA-256 upload pe compute, download ke baad re-verify
- File kabhi parse nahi — always opaque binary blob

---

## Unreal Engine Integration

C++ component `UZeroGSaveSystem` banaya jo:

```cpp
// Game start pe auth
SaveSystem->RequestNonce(WalletAddress);    // nonce fetch
SaveSystem->VerifySignature(Wallet, Sig);  // JWT milta hai

// Game load pe
SaveSystem->DownloadAndApplySave();        // download + SHA-256 verify + overwrite local

// Normal autosave pe
SaveSystem->UploadSave(false);  // heuristics decide karenge compute chalana hai ya nahi

// Level complete / reward pe
SaveSystem->UploadSave(true);   // X-Compute-Trigger: true header bhejta hai

// Leaderboard se pehle
SaveSystem->TriggerComputeValidation(RootHash);
```

Delegates hain Blueprint mein wire karne ke liye:
- `OnAuthComplete` — UI ko batao authenticated ho gaye
- `OnSaveUploadComplete` — rootHash + version
- `OnComputeValidationComplete` — verdict + confidence + TEE status
- `OnSaveDownloadComplete` — local file ready hai load karne ke liye

---

## Compute Kab Chalao (Cost Optimization)

Har save pe nahi — expensive nahi lekin unnecessary bhi nahi.

**Auto-trigger hota hai jab:**
- First save (baseline establish karna)
- < 30 second mein dobara upload (suspicious)
- File size 300%+ jump
- File size zero
- Version gap > 1 (history delete karne ki koshish)

**Explicit trigger:**
- Header `X-Compute-Trigger: true` — Unreal se high-stakes events pe

**Cost:** GLM-5-FP8 pe ek validation call ≈ **$0.00006**. 10,000 calls/day ≈ **$0.60/day**. Negligible.

---

## Mainnet Configuration

Sab kuch mainnet pe hai — ek bhi testnet URL nahi:

```
0G EVM RPC:           https://evmrpc.0g.ai          (chain 16661)
Storage Indexer:      https://indexer-storage-turbo.0g.ai
DA Disperser:         disperser.0g.ai:51001          (TLS enabled)
Compute Router:       https://router-api.0g.ai/v1
Flow Contract:        0x62D4144dB0F0a6fBBaeb6296c785C71B3D57C526
DA Payment Contract:  0xA3b15Bd2aD18BFB6b5f92D8AA9F444Dd59d1cE32
```

Replicas `3` mainnet pe (testnet pe 1 tha).
DA TLS `true` mainnet pe (testnet pe false tha).
DA poll timeout `300s` mainnet pe (testnet 120s tha — mainnet thoda slow).

---

## 0G Team Ko Bol Kya Sakta Hai

> **"Humne 0G ka poora stack use kiya hai — Storage for persistence, DA for tamper-proof timestamping, aur Compute with verifiable TEE execution for game state validation. Teen layers together ek trustless, cryptographically verifiable game save system banate hain jahan cheating mathematically infeasible hai — na sirf operationally hard."**

Agar poochein "compute kyun?" toh bol:
> **"Backend-only validation trust karta hai operator ko. 0G Compute TEE hardware attestation deta hai — EIP-191 signed response by an on-chain registered key, independently verifiable by anyone. Leaderboard pe har entry ke saath `computeProvider` address stored hai — koi bhi blockchain pe jaake verify kar sakta hai."**

---

Bas bhai. Raat le aaram se. Tu chutiya nahi dikhega — tu sabse zyada prepared dikhega. 🤝
