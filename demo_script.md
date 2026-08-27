# Verified — 3-Minute Hackathon Demo Script

Total runtime: 3:00. Timestamps assume normal speaking pace (~150 wpm). Practice with a timer once — trim the italics (stage directions) if you run long, never the terms in **bold**.

---

## [0:00 – 0:20] Hook — the problem

> "AI agents now write to databases, call payment APIs, and generate financial instructions — autonomously. The problem is: nobody proves what they actually produced was correct, or keeps evidence of it after the fact. If an AI agent makes a mistake, there's no receipt. **Verified** is a trust layer that fixes that."

*(Stay on the Dashboard hero. Let "Verify what AI produces" finish typing before you speak.)*

---

## [0:20 – 0:45] What it does, in one breath

> "Verified sits between an AI agent and whatever executes its output. Every output is validated locally first — schema, type, SQL-safety, privacy — completely on-device, nothing leaves the machine for that step. If it fails, and the fix needs real reasoning, we escalate to a **paid, on-chain-settled semantic repair** using **x402** and **Algorand**. Every outcome — pass, repair, or reject — produces a **cryptographically signed receipt**, and receipts get **Merkle-anchored to Algorand** so tampering after the fact is provable, not just discouraged."

*(This is your buzzword payload — say it clearly, don't rush it.)*

---

## [0:45 – 1:40] Live demo — verify → escalate → pay → repair

*(Navigate to **Verify**. Load a broken example — the AI Financial Agent one gives you a validation failure that needs semantic repair, not just a deterministic fix.)*

> "Here's a real payload an AI agent generated — it's structurally invalid. I hit Verify."

*(Click Verify. Show the rejected/needs-repair result and findings list.)*

> "Local validation caught it and correctly refuses to guess. To fix this, Verified requires a **settled payment before it will spend an LLM call** — that's the **x402 protocol**: an HTTP 402 Payment Required challenge, straight from the spec. No payment, no semantic repair — that's a fail-closed guarantee, not a suggestion."

*(Click "Escalate" / trigger repair. Show the 402 challenge appear.)*

> "This challenge routes through the **GoPlausible facilitator** on **Algorand TestNet**. I sign it with my Pera Wallet — real USDC settlement on-chain, not a mocked payment."

*(Connect/sign with Pera Wallet if live, or show the settled transaction reference. Then show the repair result.)*

> "Payment settles, Groq's LLM proposes a repair, and — critically — that repair is **never trusted directly**. It goes back through the exact same validation pipeline. Now it passes. And it gets an Ed25519-signed, SHA-256 hash-bound **verification receipt** — cryptographic proof this exact output was checked, repaired, and approved."

---

## [1:40 – 2:20] Live demo — Merkle anchoring on Algorand

*(Navigate to **Anchoring**.)*

> "Individual receipts are strong on their own, but we go one step further: tamper-evident **blockchain anchoring**. I select a batch of unanchored receipts..."

*(Select records, click Anchor.)*

> "...and Verified builds a **binary Merkle tree** over their hashes, computes the **Merkle root**, and commits *only that root* — never raw data — to **Algorand TestNet** in an on-chain transaction."

*(Show the anchor result / transaction ref, and the Merkle leaf visualization if it renders.)*

> "Now here's the proof that matters: I can generate a **Merkle inclusion proof** for any single receipt in that batch and verify it independently — with nothing but a public key and this proof. No backend, no trust required. If even one byte of that receipt changed, the proof fails and tampering is instantly detectable."

*(If time allows, click through to a Merkle proof / independent verify view.)*

---

## [2:20 – 2:45] Why this wins — the architecture

*(Switch to **About** → the architecture diagram if you have 15 seconds to spare; otherwise stay on Anchoring and talk over it.)*

> "End to end: local validation, deterministic repair, **x402-gated** semantic escalation through **GoPlausible** on **Algorand**, Ed25519 receipts, **Merkle-batched anchoring**, and independent public-key verification that needs zero backend trust. Every layer fails closed — uncertain always resolves to rejected, never a default 'verified.' This isn't a wrapper around an LLM call. It's verifiable infrastructure for a world where AI agents act autonomously and someone, eventually, has to prove what actually happened."

---

## [2:45 – 3:00] Close

> "Verified: the receipt layer for autonomous AI. Real x402 payments, real Algorand settlement, real Merkle anchoring, real independent verification. Thank you — happy to dig into any layer of this."

*(End on the Dashboard or the anchored-record detail page — whichever looks most "proof-complete" on screen.)*

---

## Buzzword checklist (all present above)
`x402` · `HTTP 402 Payment Required` · `GoPlausible facilitator` · `Algorand TestNet` · `USDC settlement` · `Pera Wallet` · `Ed25519 signature` · `SHA-256 hash` · `Merkle tree` · `Merkle root` · `Merkle inclusion proof` · `on-chain anchoring` · `tamper-evident` · `fail-closed` · `independent verification` · `blockchain`

## Timing safety valve
If you're running long, cut in this order: (1) the About/architecture cutaway, (2) the Pera Wallet signing detail — just say "settled on-chain" and move on, (3) the second half of the "why this wins" paragraph. Never cut the demo actions themselves — judges remember what they *saw*, not what you said.
