# Handing post-PR follow-up to Claude

Use this note to set up Claude Code to tend a pull request after it opens (failing checks, review comments, conflicts) and to turn repeated feedback into written rules. It is distilled, in this project's own words, from the post below.

Sources: [A practical guide to shipping with Claude Code](https://claude.dev/blog/the-work-after-you-open-a-pr/) (2026-11-24)

## Use this when
- Small follow-ups on your PRs keep interrupting focus work, and you lack admin rights.
- The same comment, setup step or flaky check keeps recurring.
- A team is weighing Claude Ship (Code Review, PR Steward, Claude Approvals).

## Guidance

### Commands (2026-11-24)
- Code Review is generally available; PR Steward and Claude Approvals are beta. Merge decisions stay with branch protections and an optional policy file.
- `/code-review` finds bugs, `/ship` opens a PR, reviews it and keeps working on feedback, `/steward` only tends an existing PR. All run as you.
- Review before pushing. Effort runs low to max: low shows the surest findings, higher adds shakier ones, and the last level is remembered. `--fix` edits your tree (commit first; `/rewind` may miss background edits), `--comment` posts to the PR. `ultra` runs in the cloud, needs a claude.ai login and may bill separately; see the [ultrareview docs](https://code.claude.com/docs/en/ultrareview). Local review reads `CLAUDE.md`, not `REVIEW.md`.

### What `/ship` does
1. Commits pending work as if all staged (honoring `.gitignore`), announcing it so Esc aborts; check `git status` first.
2. Pushes and opens the PR as you.
3. Reviews unless Code Review already covered the commit, then fixes findings it judges valid.
4. Watches up to seven days, working on checks, conflicts and comments until merge or close.

- It will not commit secret-looking files or rule files (`CLAUDE.md`, `REVIEW.md`, `.claude/`, `.github/`), and commits nothing in a public repository; do those by hand.
- Arguments: effort, PR number, `+name` to read a bot's comments as claims to verify, `stop`. `/steward` is the watch alone. It suits red checks and conflict loops, not a design debate. PR Steward is a different, admin-enabled service running as `claude[bot]`.

### The watch: prerequisites, cost, trust
- It runs on your machine and quota: keep the session open and awake, log in to the GitHub CLI, use PRs you opened, and give it its own checkout or worktree. Turns while you are away are billed, so stay nearby the first time.
- Outside [auto mode](https://code.claude.com/docs/en/permission-modes) every prompt stops it; a Bash `PreToolUse` or `PermissionRequest` hook in repo settings blocks it, and Windows gets no watch. See [what Claude does during a watch](https://code.claude.com/docs/en/ship-command#what-claude-does-during-a-watch).
- Run it only where everyone who can push to the base branch is trusted: it pulls the base in and runs tests with your credentials.
- Guardrails: told never to merge, git and gh limited in unattended turns, rule files left out of its commits. Gaps: typing mid-turn lifts limits, auto-merge could let a fix land, and its pushes skip git hooks, so keep required checks in CI.
- It escalates redesigns and unresolved security issues, and after three pushes on one issue reports what it tried (cf. [verification.md](verification.md)).

### Turn repeats into rules
- Conventions go in `CLAUDE.md`; review rules in root `REVIEW.md`; how to boot and exercise the app in `.claude/skills/verify/SKILL.md`; how PRs are tended in `.claude/skills/steward/SKILL.md` (mark it not user-invocable and not model-invoked).
- Promote a pattern after at least two PRs, have a person approve the PR adding it, and prune rules.
- Code Review ignores `REVIEW.md` from the PR itself, and honors path exclusions and nit limits only when the default branch is protected.
- The local watch reads the steward skill from your working copy, PR Steward from the default branch. Anyone who can merge can edit it, so review it like CI.

### Team rollout and policy
1. Agree on budget. 2. Protect the default branch (approval on latest push, Claude app off the bypass list). 3. An Owner enables Code Review on one repo. 4. Enable PR Steward in Manual mode (`@claude steward`, `@claude stop`); it never approves or merges and can be fooled by comments, so limit it to trusted collaborators. 5. Merge an observe-mode `.claude/approvals.yml`, cleared with an Owner first.
- Rules match `paths`, set a `verdict` (such as `claude: comments`, `seats: 2`) and may list `claude/code_review` as `advisory`; the strictest rule wins. Dropping the advisory line stops automatic reviews. Policies naming Code Review, overrides and custom classifiers can bill even in observe mode: tell the budget owner.
- Keep always-human paths on rules without overrides; text in a PR can sway the review.
- Observe for a week or two and compare would-be decisions with reviewers' real ones. Fix "would approve, reviewers asked for changes" first.
- Claude's approvals count on GitHub; read policy and branch rules together. To enforce: add always-human rules, drop `mode: observe`, about five minutes later comment `@claude approvals rerun`, then have an admin require the check from the Claude app.
- Keep tests, scanners and reviewers; the invoker owns the change.

See also [code-review.md](code-review.md), [verification.md](verification.md), [skills.md](skills.md).
