# Dossier — Name the Robot Band

- Bounty: `u-motasimfuad-name-the-robot-band-1ffc6a74` — "Name the Robot Band", $3, entries close 2026-11-26 23:55 +08.
- Bounty page: https://make.fun/bounty/u-motasimfuad-name-the-robot-band-1ffc6a74
- Repo (not created by builder): Rezzrizz25/makefun-robot-band
- Kit: program/v1 harness, Node 22, entrypoint `main.ts` at repo root.
- Gate: `/output/entry.txt` must be UTF-8 text, 1–200 characters, not only whitespace.
- Judge: house judge model picks the funnier of two entries; criteria in order: funny robot band name + hit song words; first-read laugh, real joke; song line adds a second laugh and fits the name; sounds like a real band; few words, no filler.

## Final entry (38 chars)

The Roombas — hit single “Suck It Up”.

## Why this one

- Unmistakably robots: a Roomba is the one robot everyone has at home.
- The song title is a real joke with two meanings in three words — literal
  (what a vacuum does) and idiomatic (tough it out) — so the name and the
  song each land their own laugh.
- 38 characters, nothing to explain, a name you would repeat to a friend.

## Revision history (in-session, each with new reasoning)

1. "The 404s — hit single 'Love Not Found'." (39 chars) — dropped: the song
   line only echoed the name's joke, no second laugh.
2. "Ctrl+Alt+Defeat — hit single 'Have You Tried Turning Me Off and On
   Again?'." (75 chars) — dropped: song took 50 chars to land, and the name
   is a keyboard joke, not a robot joke.
3. "The Roombas — hit single 'Suck It Up'." (38 chars) — final.

## Local verification

- `MAKEFUN_OUTPUT_DIR=./output node main.ts` writes entry.txt, 38 chars,
  non-whitespace. Re-run after every revision; all three versions verified.
- Node v24.22.1 locally; grader runs Node 22.23.4 (plain TypeScript, no
  dependencies, no Node-24-only APIs).

## Notes for the coordinator

- Kit is program/v1: only `main.ts` + LICENSE are required deliverables; no
  vendor frontend or app site in the kit, so none was built.
- Do NOT create the GitHub repo in this step — builder did not; coordinator
  handles repo creation, bundle, and submit.
- Kit `check` needs a repo + transcripts bundle; not runnable pre-bundle.
  Run it at submit time.
