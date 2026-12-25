# Design

## Notes

- Own words; every claim comes from the post, with its numbers and date. (.github/prompts/distill.md)
- One post takes about 400 lines of change at most. A note is under 16 KB, aiming for 4 to 9 KB. (.github/prompts/distill.md, scripts/guard.mjs)
- `SKILL.md` stays under 8 KB and its description under 520 characters; the whole skill folder has a size limit. (scripts/guard.mjs, .github/prompts/distill.md)
- Never delete or rename a note. (.github/prompts/distill.md, scripts/guard.mjs)
- `references/index.md` and `references/mods-catalog.md` are generated; never edit them by hand. (.github/prompts/distill.md)

## Guarded output

- No run of 12 words shared with a post and at most 6 percent shared six-word runs. (scripts/guard.mjs)
- Only allow-listed links; relative links must resolve. (scripts/guard.mjs)
- No risky commands such as piped downloads, sudo, recursive deletes, permission bypass, encoded payloads or eval. (.github/prompts/distill.md, scripts/guard.mjs)

## Editing by hand

- Fetch the sources and run the guard with `--sources` before committing edited notes.
- Node 22 or later; run `npm test`. (package.json, README)

## README

- README header: centred logo, centred `<h1>`, two centred badge rows at height 20.
- Show the seven skill badges (npm version, downloads, downloads per 30 days, Used by, skills.sh, views per 14 days, license); leave out any without data.
- Any alignment or spacing work follows `design-spacing-rhythm` with measured before and after.

## Using the notes

- A note names and links its post, and summarizes without long passages. (skills/claude-dev-skill/SKILL.md)
- Without Node 22 or network access, `whatsnew` falls back to comparing the site's `llms.txt` with `references/index.md`. (README)
