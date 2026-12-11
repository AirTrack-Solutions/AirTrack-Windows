# File History: app/static/js/airport_tooltip.js
Journal Revision: 1
Last Updated: 2026-12-12

## Current State
Support image previews in the delegated tooltip with hover, focus, Escape and refreshed rows.

## Entry Log

- 2026-12-12: Support image previews in the delegated tooltip with hover, focus, Escape and refreshed rows. Verified 355 labels and 230 documented generated images with Flask rendering and byte-identical static responses. Headless Chrome verified hover, focus, Escape, replacement rows and the fallback. Recover by reverting the Aircraft Table preview commit. Signed-in native Windows and installer execution were outside this verification.
