# shopify-speed-playbook

A playbook for raising a Shopify store's mobile PageSpeed / Core Web Vitals score on a client theme without removing
features, changing visuals or changing any customer step. It is built from a real project (Nov 2026, Lighthouse 13.6).

It covers:
- score math
- hard rules
- setup: a versioned test copy, the share link and the tools
- a field-then-lab audit
- a ceiling test that splits theme cost from third-party cost
- first-party fixes and their traps
- loading tracking scripts on the first interaction, with a never-hold list
- verification gates
- a bounded agent swarm
- client reporting
- a live push protocol

The playbook is plain Markdown ([Agent Skills](https://agentskills.io) format), so it works with any LLM agent.

| Files | What they hold |
|---|---|
| `skills/shopify-speed-playbook/SKILL.md` | the playbook (start with its fill-in block) |
| `skills/shopify-speed-playbook/references/loader.liquid` | the generic load-on-interaction loader for tracking scripts |
| `skills/shopify-speed-playbook/references/tools.md` | specs for the helper scripts to rebuild per store |

## Install

**Claude Code**
```
/plugin marketplace add kloc-mksd/shopify-speed-playbook
/plugin install shopify-speed-playbook@kloc-shopify-speed
```
Then, in the client's project folder, ask for example: "start the speed project for {BRAND}, live theme {LIVE_THEME_ID}".

**Other agents that read Agent Skills** (Codex, Cursor, GitHub Copilot, and others): copy
`skills/shopify-speed-playbook/` into that agent's skills folder.

**Agents that read `AGENTS.md`**: clone this repo next to the project, or open it in the session. `AGENTS.md` points the
agent at the playbook.

**Gemini CLI**
```
gemini extensions install https://github.com/kloc-mksd/shopify-speed-playbook
```

**Any chat LLM**: paste `SKILL.md` (without the front matter), fill in the block at the top, then paste the two
reference files when the playbook asks for them.

The repo is private. To install it from another account or machine, git on that machine needs access to
`kloc-mksd/shopify-speed-playbook`.
