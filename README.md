# Product Hunt Launch Sprint

An open Agent Skill that turns the official **Product Hunt MCP** (`https://mcp.producthunt.com/mcp`) into a structured, zero-slop launch strategist for Claude Code, Codex, Antigravity, and Cursor.

Raw MCP access gives an agent tools, not judgment. This skill guides your agent to inspect your actual product first, query live Product Hunt leaderboards and hourly momentum curves, calibrate distribution to your real follower count and timezone, and write an immediately usable `LAUNCH_SPRINT.md` without AI hype clichés.

---

## Prerequisite: Install the Product Hunt MCP

You must have the official hosted Product Hunt Streamable HTTP MCP connected before using this skill:

Product Hunt MCP: `https://www.producthunt.com/mcp/install`
- **URL:** `https://mcp.producthunt.com/mcp`

| Client          | Quick Setup                                                                                                                                                              |
| :-------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Claude Code** | `claude mcp add --transport http producthunt https://mcp.producthunt.com/mcp` then authenticate inside `/mcp`                                                            |
| **Codex**       | `codex mcp add producthunt --url https://mcp.producthunt.com/mcp`                                                                                                        |
| **Antigravity** | Add `"producthunt": { "url": "https://mcp.producthunt.com/mcp" }` to `~/.gemini/config/mcp_config.json`, then sign in under **Additional Options (`...`) > MCP Servers** |
| **Cursor**      | Add `{ "mcpServers": { "producthunt": { "url": "https://mcp.producthunt.com/mcp" } } }` to `~/.cursor/mcp.json`                                                          |

_(Public leaderboard and competitor discovery work right away; OAuth sign-in is only needed when checking your account eligibility, inspecting 14-day launch slot ratings, or creating/updating a draft.)_

---

## Install the Skill

### Universal Install (`skills.sh`)

```bash
npx skills add PrathamS1/product-hunt-launch-sprint
```

### By Agent Client

- **Claude Code (Plugin Marketplace):**
  ```text
  /plugin marketplace add PrathamS1/product-hunt-launch-sprint
  /plugin install product-hunt-launch-sprint@product-hunt-launch-sprint
  ```
- **Codex / Project-Local Agents:**
  Copy `skills/product-hunt-launch-sprint/` into `.agents/skills/product-hunt-launch-sprint` in your repo (or `~/.agents/skills/product-hunt-launch-sprint` globally).
- **Antigravity:**
  Copy `skills/product-hunt-launch-sprint/` into `~/.gemini/config/skills/product-hunt-launch-sprint` (global) or `.agents/skills/product-hunt-launch-sprint` (project).
- **Cursor:**
  Copy `skills/product-hunt-launch-sprint/` into `.cursor/skills/product-hunt-launch-sprint` or `.agents/skills/product-hunt-launch-sprint`.

---

## How to Use It

Invoke `/product-hunt-launch-sprint` (or ask your agent to plan your Product Hunt launch sprint):

1. **Inside a project codebase (recommended):**
   ```text
   /product-hunt-launch-sprint
   ```
   The agent inspects `package.json`, `README.md`, landing/pricing pages, and staged media in `public/` so your copy matches what actually ships.
2. **With a live product URL:**
   ```text
   /product-hunt-launch-sprint https://yourproduct.com
   ```
   Useful outside a repo (the agent explicitly flags anything a public URL cannot verify, like unreleased features or local video files).
3. **With pitch docs, PRDs, companion skills, or MCP context:**
   ```text
   /product-hunt-launch-sprint @PRD.md @marketing-notes.md
   ```

The agent will:

1. Ground facts from your product sources (without inventing metrics or features).
2. Ask concise clarifying questions (solo vs. team, self-hunt vs. hunter, real X/community audience size, home timezone, launch goal).
3. Research 5–7 recent completed leaderboards, hourly launch-day pacing (`00:01–04:00 AM PT`), competitor review complaints, and date fit via Product Hunt MCP.
4. Generate `LAUNCH_SPRINT.md` with audience-calibrated social posts (e.g., zero-link main tweets + reply-1 links for `<200`-follower accounts), local-to-PT schedules, Product Hunt composer limits, and Maker First Comment.
5. Optionally prepare your live Product Hunt draft (`start_launch` / `prepare_launch_asset` / `update_launch`) - **always pausing for your explicit confirmation before setting `launchDate` or submitting**.

---

## Repository Structure

```text
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   └── product-hunt-launch-sprint/
│       ├── SKILL.md
│       └── references/
│           ├── mcp-research-workflow.md
│           ├── anti-slop-copy-guide.md
│           ├── distribution-by-audience.md
│           └── sprint-output-template.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Contributing

Found a Product Hunt MCP schema change, a broken client install path, or a launch tactic backed by real numbers? Read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a PR.

## License

MIT
