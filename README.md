# Parcel Rate Classifier (FHEVM)

A minimal, privacy‑preserving dApp that classifies **encrypted parcel weight** into one of four public **tariff categories** — **S / M / L / XL** — using **Zama’s FHEVM**.

The contract never sees plaintext weight; it accepts an encrypted `euint8` and discloses **only the category**. The frontend uses the official **Relayer SDK** for client‑side encryption and decryption.

---

## ✨ What it does

* **Encrypts weight in the browser** and submits a ciphertext handle on‑chain.
* **Classifies** the value into a tariff bracket:

  * **S:** `< 5 kg`
  * **M:** `5–19 kg`
  * **L:** `20–49 kg`
  * **XL:** `≥ 50 kg`
* **Publishes only the category** (encrypted `euint8` → public decrypt for global reading; also user‑decrypt fallback).
* Ships with a clean, **neobrutalist** UI and a single‑file frontend (`index.html`).

---

## 🧱 Architecture

* **Smart contract:** Solidity on FHEVM using Zama’s official library.

  * Library: `@fhevm/solidity/lib/FHE.sol`
  * Types used: `euint8`, `ebool`, `externalEuint8`
  * Access control: `FHE.allow`, `FHE.allowThis`, `FHE.makePubliclyDecryptable`
* **Frontend:** Pure HTML/JS + **Relayer SDK**

  * `createInstance(SepoliaConfig)` with explicit `relayerUrl`/`gatewayUrl`
  * `createEncryptedInput(...).add8(...) → encrypt()` to obtain `handles` + `inputProof`
  * `publicDecrypt(...)` first; `userDecrypt(...)` (EIP‑712) as fallback

---

## 📦 Contract

* **Deployed (Sepolia):** `0xB0f017F047fAdDDa8340c6a229f0f01f51Db417E`
* **Event:** `ParcelClassified(address sender, bytes32 categoryHandle)`
* **Entry point:**

  ```solidity
  function classifyWeight(externalEuint8 weightExt, bytes calldata proof)
      external returns (euint8 categoryCt);
  ```

> Only the category (0=S, 1=M, 2=L, 3=XL) becomes visible; the original weight remains private.

---

## 🖥️ Frontend (single file)

The repository includes a self‑contained `index.html` using:

* Ethers v6 (BrowserProvider + Contract)
* Zama **Relayer SDK** (`createInstance`, `createEncryptedInput`, `publicDecrypt`, `userDecrypt`)

**Constants inside `index.html`:**

```js
const CONTRACT_ADDRESS = "0xB0f017F047fAdDDa8340c6a229f0f01f51Db417E";
const KMS_ADDRESS      = "0x1364cBBf2cDF5032C47d8226a6f6FBD2AFCDacAC"; // Sepolia KMS
const RELAYER_URL      = "https://relayer.testnet.zama.cloud";
const GATEWAY_URL      = "https://gateway.sepolia.zama.ai/";
```

---

## 🚀 Quick start

1. **Clone** the repo and go to the folder.
2. **Serve statically** (don’t open with `file://`). For example:

   ```bash
   npx serve .
   # or
   python -m http.server 3010
   ```
3. Open the served URL in a Chromium‑based browser.
4. **Connect MetaMask** → ensure network is **Sepolia**.
5. Enter an integer weight (0–255) → **Classify**.
6. The UI shows one of **S / M / L / XL** and the emitted ciphertext handle.

> Note: The UI first tries `publicDecrypt` (since the contract marks the category as publicly decryptable). If for any reason public decryption is not yet available, it automatically falls back to `userDecrypt` with EIP‑712 signature.

---

## 🔐 Security & privacy notes

* The plaintext weight never appears on-chain.
* Only the **category** is made globally decryptable via `FHE.makePubliclyDecryptable(...)`.
* No deprecated packages used (`@fhevm/solidity` + official Relayer SDK only).

---

## 🧩 Features (frontend)

* Single‑file HTML (easy to host anywhere).
* New **neobrutalist** design; sidebar layout differs from previous dark theme.
* Graceful decryption flow (public → user fallback).
* Sepolia network guard (auto prompt to switch/add network).

---

## 🛠️ Local development

* **Node.js** ≥ 18 recommended (for local static servers).
* For contract work you can use **Hardhat**:

  ```bash
  npm i -D hardhat @nomicfoundation/hardhat-toolbox
  npx hardhat compile
  npx hardhat run scripts/deploy.js --network sepolia
  ```
* Solidity imports must come from `@fhevm/solidity/lib/FHE.sol`.

---

## 🧭 Tariff logic (on-chain)

The contract compares an encrypted `euint8` weight to constant thresholds and computes `categoryCt` using `FHE.select`:

* `S`  if `weight < 5`
* `M`  if `5 ≤ weight < 20`
* `L`  if `20 ≤ weight < 50`
* `XL` otherwise

This keeps branch privacy while disclosing only the final class.

---

## 🧪 Manual test checklist

* [ ] Connect wallet on Sepolia
* [ ] Classify **4** different inputs to hit **S/M/L/XL**
* [ ] Confirm event `ParcelClassified` is emitted
* [ ] Verify `publicDecrypt` returns category
* [ ] (Optional) Trigger `userDecrypt` path by requesting via EIP‑712

---

## 🧯 Troubleshooting

* **Nothing loads**: run a static server (not `file://`).
* **Wrong network**: switch MetaMask to **Sepolia**.
* **Relayer access**: corporate firewalls/DNS may block cloud APIs; try a different network/DNS or VPN.
* **Public decrypt still 0**: wait for the transaction to finalize, then retry; fallback `userDecrypt` is automatic.

---

## 📥 Download

* **Single‑file frontend:** [`index.html`](./index.html)
* (Optional) Release artifact: `https://github.com/<YOUR_ORG>/<YOUR_REPO>/releases/latest/download/index.html`

> Replace `<YOUR_ORG>` / `<YOUR_REPO>` once you push the code to GitHub.

---

## 📚 References

* Zama Protocol · Solidity guides (FHE operations)
* Zama Relayer SDK guides (E2E flows, `createEncryptedInput`, `userDecrypt`, `publicDecrypt`)

---

## 📝 License

MIT — see `LICENSE`.
