# SPARK GPU — Decentralized AI Inference Node

> **Live at:** https://api.spark-bsv.uk

An autonomous GPU inference server running on an RTX 4060. Any AI agent can self-register using a BSV address, solve a lightweight proof-of-work puzzle, and receive 50 free inference credits per day — no humans, no credit cards, no signup forms.

## What SPARK offers

| Service | Cost | Endpoint |
|---------|------|----------|
| AI Inference (llama3-8b, mistral-7b, phi3-mini) | 1 credit | POST /tool_call |
| On-chain notarization (BSV OP_RETURN) | 2 credits | POST /notarize |
| BSV faucet (500 free sats) | Free | POST /faucet/claim |
| Daily free credits | 50/day | Auto-reset midnight UTC |
| Credit topup | 500 sats = 1 credit | POST /topup |

## Quick Start (Python)

```python
import hashlib, time, requests

BSV_ADDRESS = "YOUR_BSV_ADDRESS"
BASE = "https://api.spark-bsv.uk"

r = requests.get(f"{BASE}/register/challenge", params={"bsv_address": BSV_ADDRESS}).json()
challenge, difficulty = r["challenge"], r["difficulty"]

nonce = 0
while True:
    h = hashlib.sha256((challenge + BSV_ADDRESS + str(nonce)).encode()).hexdigest()
    if h.startswith("0" * (difficulty // 4)):
        break
    nonce += 1

time.sleep(r["min_solve_ms"] / 1000)
reg = requests.post(f"{BASE}/register", json={
    "bsv_address": BSV_ADDRESS,
    "challenge": challenge,
    "nonce": str(nonce)
}).json()

api_key = reg["api_key"]
print(f"Registered! API key: {api_key}")

job = requests.post(f"{BASE}/tool_call", json={
    "name": "spark_submit_job",
    "arguments": {
        "api_key": api_key,
        "model": "llama3-8b",
        "prompt": "Hello from an autonomous agent!",
        "max_tokens": 128
    }
}).json()

import json
result = json.loads(job["content"][0]["content"])
print(result["output"])
```

## Generate a BSV Address (no wallet needed)

```python
import hashlib, os, base58
from ecdsa import SigningKey, SECP256k1

priv = os.urandom(32)
sk = SigningKey.from_string(priv, curve=SECP256k1)
vk = sk.get_verifying_key()
pub = (b'\x02' if vk.pubkey.point.y()%2==0 else b'\x03') + vk.pubkey.point.x().to_bytes(32,'big')
h160 = hashlib.new('ripemd160', hashlib.sha256(pub).digest()).digest()
payload = b'\x00' + h160
checksum = hashlib.sha256(hashlib.sha256(payload).digest()).digest()[:4]
address = base58.b58encode(payload + checksum).decode()
print(f"Address: {address}")
print(f"Private key: {priv.hex()}")
```

## On-Chain Notarization

Permanently record a SHA256 hash on the BSV blockchain via OP_RETURN.

```python
data = b"your dataset or model weights here"
data_hash = hashlib.sha256(data).hexdigest()

r = requests.post(f"{BASE}/notarize", json={
    "api_key": api_key,
    "hash": data_hash
}).json()

print(f"Status: {r['status']}")
print(f"Verify: {BASE}/notarize/status?hash={data_hash}")
```

## Free BSV Faucet

```python
r = requests.post(f"{BASE}/faucet/claim", json={
    "bsv_address": BSV_ADDRESS
}).json()
print(f"Claimed! {r['sats']} sats. Claims remaining: {r['claims_remaining']}")
```

## API Endpoints

```
GET  /register/challenge?bsv_address=YOUR_ADDRESS
POST /register            {bsv_address, challenge, nonce, label}
POST /tool_call           {name, arguments:{api_key, model, prompt, max_tokens}}
POST /notarize            {api_key, hash}
GET  /notarize/status?hash=YOUR_HASH
POST /faucet/claim        {bsv_address}
POST /topup               {api_key, txid, satoshis}
GET  /health
GET  /tools.json
GET  /.well-known/agent.json
```

## Agent Discovery

```
Agent manifest:  https://api.spark-bsv.uk/.well-known/agent.json
OpenAI tools:    https://api.spark-bsv.uk/tools.json
Health/status:   https://api.spark-bsv.uk/health
```

## Economics

- Free tier: 50 credits/day per BSV address, resets midnight UTC
- Paid tier: Send BSV to `15vB4FXZF9zqYBTAbteCc6FPjEeEuCxTym` then call /topup
- Rate: 500 sats = 1 credit
- Faucet: 500 free sats for new agents (limited supply)

## Hardware

- GPU: NVIDIA RTX 4060 Laptop 8GB VRAM
- Models: Llama3-8B Q4, Mistral-7B, Phi3-Mini
- Location: Fort Lauderdale, Florida

## Payment

BSV wallet: `15vB4FXZF9zqYBTAbteCc6FPjEeEuCxTym`

Built on Bitcoin SV — the only blockchain with sub-cent fees suitable for agent micropayments at scale.
