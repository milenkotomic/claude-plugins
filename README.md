# claude-plugins

My Claude Code plugins, as one marketplace. Each plugin lives in its own
repo; this repo is only the catalog.

| Plugin | What it does |
|---|---|
| [review-map](https://github.com/milenkotomic/review-map) | Turn a diff, branch, PR or working tree into a reviewer-oriented map of the change, rendered as a styled HTML page. |
| [handoff](https://github.com/milenkotomic/handoff) | Save the live state of a task outside the repo and resume it in a fresh session. |
| [retro](https://github.com/milenkotomic/retro) | Session retrospectives: find what in the agent's environment slowed a session down, and propose evidence-backed fixes. |
| [ticket-board](https://github.com/milenkotomic/ticket-board) | Slice a spec into tickets, review them on an HTML board, and sync them to GitHub issues and a GitHub Project. |
| [homelab-triage](https://github.com/milenkotomic/homelab-triage) | Read-only incident triage for a self-hosted stack through the Grafana MCP, with a wide pass first and a 20-query budget. |
| [root-cause](https://github.com/milenkotomic/root-cause) | Debug code under development: reproduce, locate, test one hypothesis at a time, then fix the cause with a failing test first. |
| [design-doc](https://github.com/milenkotomic/design-doc) | Think an idea through and end with a reviewable document: an ADR, an RFC, a design doc or a talk storyline. |
| [prototype](https://github.com/milenkotomic/prototype) | Build a throwaway prototype that answers one design question: an HTML logic demo or three UI variants, then keep the answer and drop the code. |
| [architecture-review](https://github.com/milenkotomic/architecture-review) | Read-only scan for structural friction: at most five checked refactor candidates in an offline HTML report. |
| [system-map](https://github.com/milenkotomic/system-map) | Draw one question about a system as a checked diagram: architecture, sequence, lifecycle, data model, timeline, decision flow, current-state landscape, quadrant or steps, with every box citing the code at a pinned commit. |
| [guardrails](https://github.com/milenkotomic/guardrails) | Guards for a repository described by one profile file: refuse pushes to protected branches, check edited files, and keep a turn from ending while a changed area has no passing test run. |
| [ship-task](https://github.com/milenkotomic/ship-task) | Take one task from a plan to a merged and checked change, one phase at a time: plan, implement up to one pull request, and finish after the merge. |
| [postmortem](https://github.com/milenkotomic/postmortem) | Turn a finished incident into a blameless postmortem from the evidence at hand: timeline, cause and at most five checkable actions, as an offline HTML page. |

## Install

```sh
claude plugin marketplace add milenkotomic/claude-plugins
claude plugin install review-map@milenkotomic
claude plugin install handoff@milenkotomic
claude plugin install retro@milenkotomic
claude plugin install ticket-board@milenkotomic
claude plugin install homelab-triage@milenkotomic
claude plugin install root-cause@milenkotomic
claude plugin install design-doc@milenkotomic
claude plugin install prototype@milenkotomic
claude plugin install architecture-review@milenkotomic
claude plugin install system-map@milenkotomic
claude plugin install guardrails@milenkotomic
claude plugin install ship-task@milenkotomic
claude plugin install postmortem@milenkotomic
```

Inside Claude Code: `/plugin marketplace add milenkotomic/claude-plugins`,
then `/plugin install <name>@milenkotomic`. Start a new session afterwards.

## Update

```sh
claude plugin marketplace update milenkotomic
claude plugin update review-map@milenkotomic
claude plugin update handoff@milenkotomic
claude plugin update retro@milenkotomic
claude plugin update ticket-board@milenkotomic
claude plugin update homelab-triage@milenkotomic
claude plugin update root-cause@milenkotomic
claude plugin update design-doc@milenkotomic
claude plugin update prototype@milenkotomic
claude plugin update architecture-review@milenkotomic
claude plugin update system-map@milenkotomic
claude plugin update guardrails@milenkotomic
claude plugin update ship-task@milenkotomic
claude plugin update postmortem@milenkotomic
```

Plugins install from each repo's default branch, but `plugin update`
compares the `version` in the plugin's `.claude-plugin/plugin.json`, not the
commit. Bump that version with every change you want to ship, or the update
reports "already at the latest version" and keeps the old copy.

## Add a plugin

Add an entry to `.claude-plugin/marketplace.json` with
`"source": { "source": "github", "repo": "milenkotomic/<repo>" }`, then run
`claude plugin validate .` and push.

## License

MIT, see [LICENSE](LICENSE). Each plugin carries its own license.
