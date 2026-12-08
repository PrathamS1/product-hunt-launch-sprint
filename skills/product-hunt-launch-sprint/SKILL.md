---
name: product-hunt-launch-sprint
description: >-
  Guides AI coding agents through a rigorous Product Hunt pre-launch research workflow
  and produces an anti-slop, founder-calibrated launch sprint plan using the official
  Product Hunt MCP server (https://mcp.producthunt.com/mcp). Activate when a user runs
  /product-hunt-launch-sprint or asks to plan a Product Hunt launch, benchmark recent
  leaderboards, design a pre-launch week X/community sprint, craft PH copy, or prepare
  and schedule a launch draft.
---

# Product Hunt Launch Sprint

Turns live Product Hunt MCP data and real product context into a concrete, anti-slop pre-launch sprint and launch-day runbook (`LAUNCH_SPRINT.md`), plus optional Product Hunt draft preparation.

## Workflow

### Phase 0 - Prerequisite Check (`producthunt` MCP)

Verify that the `producthunt` MCP server (`https://mcp.producthunt.com/mcp`) is connected and its tool schemas are available before proceeding.

- **If `producthunt` MCP tools are absent:** Stop and guide the user to install/enable `https://mcp.producthunt.com/mcp` for their agent client (Claude Code, Codex, Antigravity, or Cursor), then retry once connected.
- **Public vs. OAuth scope:** Discovery tools (`get_product_leaderboard`, `get_launch_day_timeline`, `search_products`, `get_product_profile`, `get_alternatives`, `get_categories`) work without OAuth sign-in on public endpoints. Account-scoped tools (`get_my_account`, `list_my_launches`, `get_launch_context`, `suggest_launch_days`, `start_launch`, `prepare_launch_asset`, `update_launch`, `submit_launch`) require OAuth sign-in. Run public research even if OAuth is unavailable, and clearly ask the user to authenticate if they want draft inspection, date availability, or live scheduling.
- **Inspect schemas first:** Always inspect each MCP tool's JSON schema before calling it. Never guess argument names.

### Phase 1 - Multi-Source Product Discovery (Zero Invention)

Ground every single claim, feature, metric, pricing tier, and asset path in primary sources before running market research. Select whichever mode(s) match what the user provided:

1. **Codebase Mode (Highest Fidelity):** When invoked inside a project workspace, inspect `package.json`, `README.md`, marketing/landing pages, pricing config, public routes, and staged media under `public/` (images, videos, logos). Record exact character counts, real pricing, free vs. paid boundaries, and actual staged asset paths.
2. **Docs / Artifacts / Companion MCP Mode:** If the user references a PRD, pitch doc, existing skill, artifact, or another MCP server holding product knowledge, read those sources first and reconcile them with the codebase if both exist.
3. **Live URL Mode:** When invoked outside a project repo with only a live URL, fetch/read the URL content (homepage, pricing, docs) to understand positioning. Explicitly note to the user that URL-only discovery may miss unreleased launch features, local demo videos, or exact coupon setup.

**Strict Grounding Rule:** Never invent features, user counts, ARR, testimonials, investor backing, or promotional coupons that were not observed in source files, live pages, or user answers.

### Phase 2 - Focused Founder Clarifications (Ask Before Guessing)

Before running deep synthesis, ask one concise batch of questions strictly covering what could not be determined from Phase 1:

1. **Team & Hunting Mode:** Solo founder or team? Self-hunted organically or using an external hunter?
2. **Real Distribution Surface:** Current X/social follower count (and typical post impressions), newsletter/waitlist size, Discord/Slack/community reach, or active users/featured creators.
3. **Home Timezone:** Needed to map Product Hunt's Pacific Time (`America/Los_Angeles`) midnight launch and 4-hour randomized window cleanly into the founder's waking hours.
4. **Launch Goal & Target Week:** Preferred start week and priority - Top 3–5 Product of the Day badge (softer weekend/Monday) vs. maximum weekday traffic (Tuesday–Thursday).
5. **Launch Perk & Output Destination:** Any active PH-exclusive promo code configured in billing (yes/no + terms), and where to write the sprint file (default `LAUNCH_SPRINT.md`).

Wait for answers instead of fabricating persona assumptions.

### Phase 3 - Live Product Hunt MCP Research

Run the empirical benchmark protocol documented in [mcp-research-workflow.md](./references/mcp-research-workflow.md):

- Query `5–7` consecutive completed daily leaderboards (`get_product_leaderboard`) to capture `#1`, `#3`, `#5`, and `#10` point cutoffs, unfunded/solo-maker ratio, and weekday vs. weekend ceilings.
- Pull hourly curves (`get_launch_day_timeline`) on `2–3` recent launches in adjacent or visual categories to calibrate the `00:01–04:00 AM PT` randomized-window target.
- Query `search_products`, `get_product_profile`, `get_alternatives`, and `get_categories` for `3–5` direct or adjacent competitors to extract real user praise, review complaints (pricing, paywalls, UX friction), tagline patterns, and category saturation.
- If authenticated, run `get_launch_context` (`url`) and `list_my_launches` / `suggest_launch_days` to check existing drafts, slot availability, sitewide busy flags, and active contests. **Never** call `update_launch` to set `launchDate` without explicit user approval.

### Phase 4 - Generate the Launch Sprint File

Before writing any copy or schedule, read:

- [anti-slop-copy-guide.md](./references/anti-slop-copy-guide.md) - strict ban list against AI clichés, fake urgency, and PH editorial exclusion traps.
- [distribution-by-audience.md](./references/distribution-by-audience.md) - distribution mechanics calibrated cleanly to small (`0–200`), mid (`200–2,000`), and larger (`2,000+`) audiences.
- [sprint-output-template.md](./references/sprint-output-template.md) - concrete structure for the output file.

Write the finished launch sprint file (default `LAUNCH_SPRINT.md`, or the artifact/file path requested). Ensure every social post, DM template, tagline (`<= 60` chars), description (`6–500` chars), media order, and hourly action reflects the founder's real audience size, timezone, and staged product assets.

### Phase 5 - Optional Live Product Hunt Draft Preparation

Only if the user asks to create or update a live Product Hunt draft after reviewing the sprint:

1. Check `get_my_account` and `list_my_launches` / `get_launch_context`.
2. Initialize (`start_launch`) or update (`update_launch`) draft fields cleanly (uploading local media via `prepare_launch_asset` when needed).
3. **Hard Safety Gate:** Present a full summary of the exact draft (name, URL, tagline, description, categories, topics, media, promo, and proposed `launch_date`) and wait for explicit user confirmation before setting `launchDate` or calling `submit_launch`.
