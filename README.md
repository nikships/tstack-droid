# tstack-droid

Everyday shipping, review, and PR lifecycle skills remade natively for
[Factory Droid](https://docs.factory.ai) and **Droid Office** (adapted from
[`t3dotgg/tstack`](https://github.com/t3dotgg/tstack)).

Every skill runs cleanly in both **Droid Office** (using Office MCP tools, floor
branch conventions, Asks inbox routing, and Whiteboard artifacts) and standalone
**Factory Droid** (`droid` CLI and Factory App).

## Skills

| Skill | Trigger | What it does |
| --- | --- | --- |
| `full-send` | `"full send"` / `/full-send` | Drives a change unattended from implementation through direct proof, `sol-loop`, PR filing, CI/bot babysitting, and merge. |
| `full-stop` | `"full stop"` / `/full-stop` | Runs the full `full-send` pipeline and stops at the merge gate with the PR open and ready for you to merge. |
| `council` | `"council"` / `/council` | Convenes three flagship models from distinct providers in parallel and iterates until they converge, recording round scores in the PR description. |
| `sol-loop` | `"sol loop"` / `/sol-loop` | Runs a bounded, anti-scope-creep adversarial review loop with OpenAI GPT Sol until both agents agree. |
| `file-pr` | `"file a PR"` / `/file-pr` | Opens or updates a concise, problem-first pull request using `--body-file` and fork-safe target resolution. |
| `takeover` | `"take over"` / `/takeover` | Finishes someone else's PR, branch, Droid session, or Droid Office worker handoff while preserving human contributor credit. |
| `babysit-pr` | `"babysit"` / `/babysit-pr` | Watches a PR asynchronously with `pr-wait` (`fireAndForget: true`) across CI, Greptile, Macroscope, Factory Droid Review, and human reviews, fixing real findings. |
| `modernize` | `"modernize"` / `/modernize` | Audits an older PR against base-branch drift (`MODERNIZE`, `REWORK`, or `CLOSE`) and rebases cleanly in an isolated worktree. |
| `leaving-pr-comments` | *(automatic)* | Formats agent-authored GitHub PR comments and review thread replies (`user-invocable: false`). |

### Skill composition

Install the full folder when using composite workflows:

- `full-send` calls `sol-loop`, `file-pr`, `babysit-pr`, and `leaving-pr-comments`.
- `full-stop` builds on `full-send`.
- `takeover` calls `modernize`, `file-pr`, `babysit-pr`, and `leaving-pr-comments`.
- `file-pr`, `babysit-pr`, and `modernize` use `leaving-pr-comments`.

## How it maps to Droid & Droid Office

- **Multi-model review (`council` & `sol-loop`)**:
  - **Droid Office**: inspects live quotas, subscription/DroidProxy routes, cooldowns, and owner notes via `team_models`, spawns read-only review subagents with `team_hire(worktree: false)`, wakes automatically on `team_report`, sends Round 2+ deltas via `team_message`, and cleans up desks with `team_review` + `team_dismiss`.
  - **Standalone Droid**: delegates via `rex-subagents` when configured in `AGENTS.md`, read-only custom droids in `.factory/droids/` (`Task` + `resume`), or headless read-only `droid exec -m <model> -r high -o json` (`-s <session_id>` for follow-up rounds).
- **Event-driven PR watching (`babysit-pr` & `scripts/pr-wait`)**:
  - Launches `pr-wait` in the background via Droid's `Execute` (`fireAndForget: true`), waking the session automatically on exit (`0` ready/merged, `1` action needed, `2` lock/usage error) without polling loops.
  - Droid Office subagents report active background waits with `team_report(progress: true)` so leads see they are waiting on CI rather than finished.
- **Questions & floor safety**:
  - Routes blocking questions through `AskUser` (reaching the desk terminal, `/dashboard`, and Android Asks inbox in Droid Office) or `team_report(question: true)` for subagents.
  - Honors `.droid-office/floor-branch.json`, isolated worktrees, `--body-file` Markdown submission, and explicit `--repo <owner>/<repo>` targeting on forks.

## Install

With the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add nikships/tstack-droid -a droid -g
```

Or clone directly into your personal or repository skills folder:

```bash
git clone https://github.com/nikships/tstack-droid.git
cp -R tstack-droid/skills/* ~/.agents/skills/      # personal (global)
# or:
mkdir -p .factory/skills && cp -R tstack-droid/skills/* .factory/skills/   # project
```

> Droid discovers personal skills from both `~/.agents/skills/` and `~/.factory/skills/`. Install into one personal folder (not both) to avoid duplicate-skill warnings in `/diagnostics`.

## Requirements

- [Factory Droid CLI](https://docs.factory.ai/droid-cli/overview) (`droid`) or **Droid Office**.
- Authenticated [GitHub CLI](https://cli.github.com/) (`gh`).
- `python3` (3.10+ standard library) for `skills/babysit-pr/scripts/pr-wait`.
- Access to GPT Sol (`sol-loop`) or three model providers (`council`) in your Droid / Droid Office configuration.

## Customize

Keep personal defaults — such as your preferred `council` models, non-blocking delegates, or `rex-subagents` routing — in `~/.agents/AGENTS.md` or your project's `AGENTS.md` so skill updates never overwrite them.

## License

[MIT](LICENSE)
