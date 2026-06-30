# chain-of-verification

[![License: MIT](https://img.shields.io/github/license/Zavelinski/chain-of-verification)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-8A2BE2)](https://claude.com/claude-code)

Draft an answer, generate independent verification questions about its claims, answer them, and revise: a self-verification loop (CoVe) that reduces hallucination.

## What you get

`/chain-of-verification` (skill): see [SKILL.md](skills/chain-of-verification/SKILL.md) for the method, the evidence behind it, compose-with, and honest limits. Skill-only by design: no always-on overlay, zero per-session cost.

## Install

### Option 1 - claude-code-skills marketplace (recommended)

```bash
/plugin marketplace add Zavelinski/claude-code-skills
/plugin install chain-of-verification@claude-code-skills
```

### Option 2 - standalone marketplace

```bash
/plugin marketplace add Zavelinski/chain-of-verification
/plugin install chain-of-verification@chain-of-verification
```

## License

MIT

---

Part of the **[claude-code-skills](https://github.com/Zavelinski/claude-code-skills)** collection: a one-line [Claude Code](https://claude.com/claude-code) plugin marketplace of focused skills, plugins, and MCP servers.

```
/plugin marketplace add Zavelinski/claude-code-skills
```
