# Offline Reversible PII Anonymizer for ChatGPT, Claude & LLMs

A single-file, zero-dependency HTML tool that masks sensitive personal & business data before pasting text into ChatGPT, Claude, or Gemini — and **reversibly restores the real values** on the AI reply strictly in local browser RAM.

## Features
- Deterministic structured tokens (`[PERSON_1]`, `[COMPANY_1]`, `[IBAN_1]`, `[EMAIL_1]`, `[SECRET_1]`) so AI replies stay coherent
- Local regex + checksum detectors: IBANs, Luhn-validated credit cards, SSNs, EU VAT / DNI / NIE tax IDs, emails, phone numbers, IPv4, OpenAI/Stripe/GitHub/AWS keys & JWTs
- Custom entity list for client/project names
- Strictly RAM-only (zero `localStorage`, zero cookies, zero network requests)

## Live Browser Version
Try it immediately: https://tools.untracked.tools/llm-pii-anonymizer/

## Run Locally
Open `index.html` in any modern browser. Verify **0 network requests** in DevTools.

---
Built by [Untracked Software](https://untracked.tools) — 60+ single-file offline privacy & utility tools.
