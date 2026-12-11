# File History: app/templates/partials/_aircraft_type_cell.html
Journal Revision: 1
Last Updated: 2026-12-12

## Current State
Map exact saved Type labels to local unmarked WebPs and retain the native tooltip for other labels.

## Entry Log

- 2026-12-12: Map exact saved Type labels to local unmarked WebPs and retain the native tooltip for other labels. Verified 355 labels and 230 documented generated images with Flask rendering and byte-identical static responses. Headless Chrome verified hover, focus, Escape, replacement rows and the fallback. Recover by reverting the Aircraft Table preview commit. Signed-in native Windows and installer execution were outside this verification.
