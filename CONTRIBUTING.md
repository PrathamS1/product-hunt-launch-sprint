# Contributing

## How This Repo Is Laid Out

`skills/product-hunt-launch-sprint/SKILL.md` is the entry point loaded into an agent's context window—keep it lean and procedural. Detailed lookup tables, copy rubrics, and output templates belong in `skills/product-hunt-launch-sprint/references/*.md` (progressive disclosure). `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` handle Claude Code marketplace installs.

## What Actually Moves the Needle

- **Product Hunt MCP schema updates:** Fixes when `https://mcp.producthunt.com/mcp` changes tool names, parameters, or response fields.
- **Evidence-backed launch rules:** Distribution or copy adjustments grounded in real launch numbers (state what actually happened on a real launch, not theory).
- **Client compatibility fixes:** Install, discovery, or path fixes for Claude Code, Codex, Antigravity, Cursor, or `skills.sh`.
- **Tighter prompts and references:** Trimming dead weight from `SKILL.md` or `references/` so agents burn fewer tokens and follow instructions more reliably.

## What Gets Closed

- AI-generated marketing copy, buzzword lists, or generic "growth hack" checklists.
- Anything that violates Product Hunt rules (upvote rings, comment pods, DM spam templates, automated voting).
- Bloating `SKILL.md` with long examples that belong in `references/`.
- Speculative rewrites without testing the skill in a real agent session.

## Local Checks Before Opening a PR

Run this from the repo root to verify the plugin manifests, `SKILL.md` frontmatter, and relative reference links:

```bash
node -e '
const fs = require("fs");
for (const p of [".claude-plugin/plugin.json", ".claude-plugin/marketplace.json"]) {
  JSON.parse(fs.readFileSync(p, "utf8"));
}
const skill = fs.readFileSync("skills/product-hunt-launch-sprint/SKILL.md", "utf8");
if (!/^---\r?\nname:\s*product-hunt-launch-sprint\r?\ndescription:/m.test(skill)) {
  throw new Error("Invalid SKILL.md frontmatter");
}
for (const [, ref] of skill.matchAll(/\]\((\.\/references\/[^)]+)\)/g)) {
  const full = "skills/product-hunt-launch-sprint/" + ref.slice(2);
  if (!fs.existsSync(full)) throw new Error("Missing reference: " + full);
}
console.log("OK");
'
```

## Opening a PR

- Keep it to one change per PR with a small diff.
- In the PR description, state: the problem you hit, which agent client you tested on (Claude Code, Codex, Antigravity, or Cursor), and what changed in the generated `LAUNCH_SPRINT.md` or MCP flow.
- For larger workflow changes, open an issue first so we can align on the approach before you write the diff.
