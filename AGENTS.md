# YouTube Recall

A Firefox MV3 add-on. Run `npm run check` (lint + the offline suites) before any commit.

`npm run test:live` is separate because it hits archive.org and real YouTube: slow,
rate-limited, and dependent on third-party videos keeping their state. `test/run.mjs`
prints a preflight warning when archive.org is refusing requests — read that line
before treating a failure as a code bug.

## Pointers

- **Verifying in a real browser** — `test/live-firefox.mjs` loads the add-on into a
  real Firefox against real youtube.com and asserts on the content script's own
  console output. Reach for it before driving a browser by hand: the Firefox-specific
  parts (`background.scripts` rather than a service worker, the sandbox global, MV3
  host permissions) exist nowhere else, and every other suite stubs something.
- **Why the code is shaped as it is** — README, "Things that were not obvious". Read
  it before changing `classify`, the archive probes, or the panel's anchor gate; each
  of those encodes a measured fact that looks arbitrary without the note.
- **Submitting to addons.mozilla.org** — REVIEWERS.md for the per-permission
  justification, LISTING.md for the store copy.

## Harnesses show the add-on, never a snapshot of it

`test/shot/shot.html` and `test/preview.html` render the real `content.js` against
recorded data. They may stub transport — the port, the network — but every field the
panel displays comes from the live code path, because a frozen fixture silently keeps
rendering whatever shape the code had on capture day. Both have already drifted this
way once each.

## Killing processes

`web-ext run` starts a Firefox indistinguishable from the user's own. Kill it by the
PID captured when you started it (`Start-Process -PassThru`, `$!`). `Stop-Process
-Name firefox` and `pkill -f firefox` match the user's running browser as well, and
have already closed their session once.
