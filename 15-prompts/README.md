# 15 Agent Prompts That Actually Close

![cover](../assets/15-agent-prompts.png)

> Prompts I use in production. Each one runs daily in my Sentinel or Hermes runtime. No theory, no filler.

## Four categories

- **edge-calculation** (3 prompts) — probabilistic edge estimation for prediction markets
- **content-generation** (4 prompts) — single-post + thread + reply variants with voice constraints
- **classification** (4 prompts) — Haiku-grade routing for image/category/intent
- **research** (4 prompts) — RSS digest, source enrichment, fact-grounding before publish

## Format

Each prompt ships with:
- ROLE (1 line)
- OUTPUT shape (JSON schema)
- GUARD rules (when to refuse)
- 1 example input → 1 example output

## Status

🚧 Sanitized prompts coming next push. They run on Anthropic API (Claude Haiku 4.5 + Sonnet 4.6).

---

*Part of [AgnOps](../README.md) · @AgnOps on X*
