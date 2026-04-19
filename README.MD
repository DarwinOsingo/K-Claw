# K-Claw

**Kenya's first local AI skill pack for financial compliance.**

Run M-Pesa, KRA, eTIMS, and NHIF/NSSF AI workflows entirely on your own hardware.  
No data leaves your machine. No cloud subscriptions. No API keys sent to third parties.

Built on [OpenClaw](https://openclaw.ai) + [Gemma 4](https://ai.google.dev/gemma) via Ollama.

---

## Skills

| Skill | What it does |
|---|---|
| `mpesa-daraja` | STK push, transaction status, B2C, C2B via Safaricom Daraja API |
| `kra-itax` | PIN validation, tax obligation lookup, iTax compliance queries |
| `kra-etims` | eTIMS e-invoicing, VAT invoice verification |
| `nhif-nssf` | Contribution calculation, remittance status |

---

## Requirements

| Tier | RAM | Model |
|---|---|---|
| Basic | 8 GB | Gemma 4 E4B |
| Standard | 16 GB | Gemma 4 26B MoE |
| Premium | 32 GB+ | Gemma 4 31B |

---

## Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/YOUR_USERNAME/k-claw.git
cd k-claw

# 2. Copy env template and add your API keys
cp docker/.env.example docker/.env

# 3. Start everything
cd docker && docker compose up
```

OpenClaw will be available on WhatsApp/Telegram once configured.  
Your credentials and documents never leave your machine.

---

## Who is this for?

- Accounting firms handling KRA compliance for multiple clients
- SACCOs processing M-Pesa float and reconciliations  
- Fintech developers building on Daraja who want a local AI assistant
- Any Kenyan business that can't send financial data to the cloud

---

## Roadmap

- [x] Repo structure
- [ ] `mpesa-daraja` skill
- [ ] Docker environment (OpenClaw + Ollama)
- [ ] `kra-itax` skill
- [ ] `kra-etims` skill
- [ ] ChromaDB RAG tier
- [ ] ClawHub publish

---

## Built by

[Darwin Osteen](https://github.com/YOUR_USERNAME) — ML Researcher, JKUAT  
Nairobi, Kenya

---

*K-Claw is not affiliated with Safaricom, KRA, or the Kenya Revenue Authority.*