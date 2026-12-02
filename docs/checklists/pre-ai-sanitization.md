# Checklist: Pre-AI Abstraction & Sanitization

Quick 30-second gate before creating any generic prompt, blueprint, or public toolkit entry.

## 3-Second Rule
- [ ] **Could this appear in a public tech blog without revealing my employer or project?**

## Must Never Appear in Generic Prompts / Public Repos
- [ ] Company names, subsidiaries, customer names, or employee names
- [ ] Internal domains, hostnames, IP ranges, VPN/proxy URLs, or ticket IDs
- [ ] Raw logs, stack traces, SQL schemas with internal table names, or real payloads
- [ ] Proprietary business rules, pricing formulas, or unreleased product plans
- [ ] Credentials, API tokens, certificates, or OAuth client IDs

## Safe Abstraction Pattern
- Replace concrete entities with neutral placeholders (`[SYSTEM_A]`, `[PARTNER_API]`, `[PII_FIELD]`).
- Fill placeholders **only** inside approved enterprise AI tools on the corporate device.
