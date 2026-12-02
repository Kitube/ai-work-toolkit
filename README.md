# ai-work-toolkit

Generic, vendor-neutral AI roles, architecture blueprints, and engineering checklists rendered as a static documentation site via **MkDocs Material** and **GitHub Pages**.

## Core Rules
- **100% Generic:** Never commit company names, internal domains, logs, credentials, or proprietary business logic.
- **Prompt-First + Placeholders:** Every role and blueprint starts with a compact copy-paste prompt (`< 300` words) using explicit `[PLACEHOLDER]` tokens to be filled in locally inside approved enterprise AI tools.

## Structure
- `docs/roles/` – Compact system prompts for constrained LLMs
- `docs/blueprints/` – System architecture patterns, trade-offs, and Mermaid diagrams
- `docs/checklists/` – Engineering, security, and review checklists
- `templates/` – Authoring templates (not published to the live site)
