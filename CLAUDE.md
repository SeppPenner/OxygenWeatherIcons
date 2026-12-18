# Project rules for Claude

## What this is

OxygenWeatherIcons is a set of weather SVG icons from the Oxygen icon team, mapped to the
OpenWeatherMap condition ids. There is no code and no build step. `Readme.md` holds the mapping table.

- The `*.svg` files in the repository root are the icons.
- `Readme.md`: the table that maps each OpenWeatherMap id to an icon.

## Editing it

- Keep the mapping table in `Readme.md` in step with the icon files.
- `clear-night_Workaround.svg` is an alternate of `clear-night.svg`, both are kept on purpose.

## Known quirks

- **These icons are not owned by this project.** They are the Oxygen team's icons under KDE / LGPL,
  as the readme states. Do not relicense them or strip the attribution.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.3.0 (2026-12-18)** : Short description.`
3. Commit that, tag it with the plain version number (no `v` prefix), push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
