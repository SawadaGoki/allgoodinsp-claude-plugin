---
name: design-with-references
description: >-
  Ground web design work in curated real-site references via the AllGoodInsp MCP.
  Use when building or restyling a website, landing page, or marketing/brand page
  and visual design quality matters — or when the user asks for design references,
  wants output that "doesn't look AI-generated", or mentions AllGoodInsp.
---

# Design with References

Underspecified prompts make models fall back to high-frequency patterns — the generic AI look (Inter, purple gradients, three-card grids). This skill replaces that with evidence: 2-5 hand-reviewed reference sites whose design decisions are verbalized, synthesized into a DESIGN.md the project keeps and every later generation obeys.

Requires the AllGoodInsp MCP server (bundled with this plugin; free tier available).

## Workflow

### 1. Check the brief

Assess four things: Purpose, Audience, Tone, Scope. If two or more are unclear and the user is present, ask 1-2 questions. Otherwise infer conservatively and proceed.

### 2. Find references

Call `search_sites` 2-3 times from different angles — one query for the page's purpose/industry, one for the desired mood, optionally one for a structural trait ("long-scroll storytelling", "dense product grid").

Pick 3-5 references:
- At least one must share the page's **purpose** (same job, e.g. convert, present work, explain a product).
- Not all should be structurally unusual — anchor with one conventional-but-excellent site.
- 1 reference = imitation, 2 = awkward blend, 3+ = genuine synthesis.

### 3. Confirm allocation (interactive sessions only)

Tell the user which reference you plan to use for each aspect — color, typography, layout, sections — and adjust via `aspect_overrides` if they redirect. When running autonomously, skip and let automatic allocation decide.

### 4. Synthesize into DESIGN.md

Call `extract_essence(site_ids, brief[, aspect_overrides, reference_intents])`.

The output is a complete DESIGN.md. **Save it verbatim as `DESIGN.md` at the project root**, then add one line to the project's `CLAUDE.md` / `AGENTS.md`:

> Design tokens and rules: see DESIGN.md — its frontmatter tokens and `:root` block are binding.

### 5. Implement

Call `get_methodology()` once for universal craft rules, then build. Treat DESIGN.md as normative: `:root` values verbatim, section order as listed, motion within the energy level the Motion section documents, and every item under Do's and Don'ts enforced.

### 6. Verify visually

Render the page and screenshot it (browser tools, Playwright, or Chrome DevTools MCP), then compare against DESIGN.md:

- Colors exactly match the `:root` values — no substitutions, no added brand colors.
- Heading weight, tracking, and size ratios match the Typography section.
- Spacing rhythm matches Layout & Spacing.
- No banned pattern slipped in: emoji icons, gradient backgrounds, three-card feature grids, generic CTA copy, pure #fff/#000 backgrounds.

Fix and re-screenshot; 2-3 iterations is typical.

### 7. Final check

Call `self_review()` and fix any reported violations before presenting the result.

## Fallback without MCP

The same synthesis is available over REST:

```
POST https://api.allgoodinsp.com/v1/extract-essence
{ "site_ids": ["<id>", "<id>", "<id>"], "brief": "<design goal>" }
```

Search: `GET https://api.allgoodinsp.com/v1/search?q=<query>`. Docs: https://allgoodinsp.com/docs/api
