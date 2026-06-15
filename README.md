# cursor-workflows

A set of Cursor **project rules** for day-to-day dev work, designed to be loaded into any
project via Cursor's **Remote Rule (GitHub)** import — no plugin, no local-plugin gate, no
admin needed.

Each rule is a self-contained `.mdc` file at the repo root. The GitHub importer scans every
`.mdc` in the repo, so keeping this repo rules-only means an import pulls exactly these and
nothing else.

## Rules

| Rule | Mode | What it does |
| --- | --- | --- |
| `commit-message-style.mdc` | Apply Intelligently | Concise commit messages — imperative subject + a few bullets, no walls of text. |
| `commit-workflow.mdc` | Apply Intelligently | Per-commit discipline: green-before-commit, explicit staging, `git commit -F`, push per commit, log plan deviations. |
| `docker-outside-sandbox.mdc` | Apply Intelligently | Run Docker with `required_permissions: ["all"]`; honor the repo's documented Docker workflow. |
| `jira-plan-sync.mdc` | Apply Intelligently | Sync the plan / tech-debt lifecycle to Jira via the `atlassian` MCP (Phase 0 / Phase 2 / on-demand). Self-contained defaults; needs the Atlassian MCP to actually write. |
| `pragmatic-comments.mdc` | Always Apply | Comment only non-obvious intent/constraints/trade-offs; no narration, no IDs in source. |
| `executing-approved-plans.mdc` | Always Apply | Autonomous execution protocol for plans with `Status: Approved` (per-commit gate, push policy, mark Completed). |

**Mode recap** (set by frontmatter):
- *Apply Intelligently* = `alwaysApply: false` + a `description`. The agent pulls the rule in when the description is relevant.
- *Always Apply* = `alwaysApply: true`. Included in every chat in the project.

## Load it into a project (Remote Rule via GitHub)

1. In Cursor: **Settings → Rules, Commands**.
2. Next to **Project Rules**, click **`+ Add Rule` → Remote Rule (GitHub)**.
3. Paste this repo's URL (public, or any repo you have access to). Cursor scans for `.mdc` files and imports them.

Imported rules land in `.cursor/rules/imported/` (relative paths preserved) and show up under
**Settings → Rules**, where each can be toggled on/off.

> **Known gotcha (2026):** some Cursor versions download remote rules to a global cache
> (`~/.cursor/projects/<project>/rules/<repo>/`) instead of syncing them into the project's
> `.cursor/rules/imported/`, so they don't apply. If yours doesn't pick them up, update Cursor
> or copy the files into the project's `.cursor/rules/` manually. Remote rules also don't
> auto-update with the source repo — re-import to refresh.

### Alternatives to the GitHub importer

- **Clone & copy:** put these `.mdc` files under a project's `.cursor/rules/` and commit them —
  they're version-controlled project rules the whole team gets on clone.
- **Team Rules (admin):** paste a rule's content into **Dashboard → Team Rules** to push it
  org-wide with no repo at all (Team/Enterprise plans).

## Publish

```bash
git add .
git commit -m "feat: dev rules set"
git push
```

## Notes

- `jira-plan-sync` only *writes* to Jira when the `atlassian` MCP server is configured;
  otherwise it self-scopes out or prints a dry-run preview. Per-repo behavior is tunable via
  `<repo-root>/.cursor/dev-toolkit.json` (see the rule's `Default config` block).
- Keep each rule focused and under ~500 lines (Cursor's guidance). Split if they grow.
