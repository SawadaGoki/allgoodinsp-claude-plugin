# AllGoodInsp — Claude Code plugin

Ground AI web design in curated real-site references. This plugin connects Claude Code to the [AllGoodInsp](https://allgoodinsp.com) MCP server — 900+ hand-reviewed marketing, brand, and portfolio sites whose design decisions are written out — and teaches the agent a reference-grounded design workflow.

## What you get

- **`design-with-references` skill** — search references → synthesize 2–5 of them with `extract_essence` into a ready-to-save `DESIGN.md` (design tokens, CSS custom properties, motion notes, section structure, binding do's-and-don'ts) → implement against it → verify with screenshots → `self_review()`.
- **`/design-from-references` command** — the same workflow as a one-shot slash command: `/design-from-references SaaS landing page, confident and minimal`.
- **MCP server config** — `https://mcp.allgoodinsp.com/` (Streamable HTTP), bundled so one install wires everything.

## Install

```
/plugin marketplace add SawadaGoki/allgoodinsp-claude-plugin
/plugin install allgoodinsp
```

Or install just the skill with the cross-agent skills CLI:

```
npx skills add SawadaGoki/allgoodinsp-claude-plugin
```

## Auth

First use triggers the server's Google OAuth flow. API-key auth also works (`Authorization: Bearer agi_...` — generate one at [allgoodinsp.com](https://allgoodinsp.com) → Account). The free tier is granted automatically on first authenticated call.

## Why references

Underspecified prompts make models fall back to high-frequency patterns — the generic AI look. Every AllGoodInsp reference is hand-reviewed with its decisions verbalized, including motion and information architecture, and `extract_essence` merges several references into one document the agent obeys instead of a pile of screenshots to average. See [how this compares](https://allgoodinsp.com/compare) to screenshot libraries and style extractors.

## Links

- Gallery: https://allgoodinsp.com
- MCP guide: https://allgoodinsp.com/docs/mcp
- REST API: https://allgoodinsp.com/docs/api
