# Product

## Who it is for

- Users of Claude Code, Codex and other agent hosts who want the claude.dev blog available as short notes. (README)

## The job

- An unofficial skill that distills blog posts into own-words notes, with a script to list, search and read posts. It is not affiliated with Anthropic. (README)

## Main flows

- `whatsnew`, `index`, `search` and `read` through `scripts/claude-dev.mjs`. (README)
- An hourly workflow detects new posts, rebuilds the index, distills up to 3 posts, guards the result and releases. Failed posts are retried. (README, .github/workflows/update.yml)
- Install through `npx skills`, the Claude plugin, the Codex marketplace, the Gemini extension or the release ZIP with `SHA256SUMS`. (README)

## Deliberately not done

- No long passages from posts; summarize and link. (skills/claude-dev-skill/SKILL.md)
- No installing of a mod or plugin without asking. (skills/claude-dev-skill/SKILL.md)
- The automated model never changes scripts, workflows or the other parts of `SKILL.md`; people do. (README)

## Invariants

- Keep the "unofficial" wording; any rename is the owner's decision.
- Claude and Codex marks are reproduced unchanged. (README)
- User and project instructions come first; name and link the post; when a note and a newer post disagree, follow the post and say so. (skills/claude-dev-skill/SKILL.md)
- For versioned API facts prefer the official documentation. (skills/claude-dev-skill/SKILL.md)
- Distillation pauses when the source site's terms change, until `data/policy.json` is updated. (README)
- Rights holders can open an issue; distillation can be paused and releases withdrawn. (README)
- A new published skill appears on the maintainer's website; `web-card.json` numbers must be measurable from the repository.

See also `README.md`.
