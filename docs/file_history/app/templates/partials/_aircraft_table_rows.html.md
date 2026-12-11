# File History: app/templates/partials/_aircraft_table_rows.html
Journal Revision: 1
Last Updated: 2026-12-12

## Current State
Use the shared Type cell for rows refreshed by search and pagination.

## Entry Log

- 2026-11-27 — Included this file in the release integration scope from the signed-off .158 handoffs.

- 2026-12-12: Use the shared Type cell for rows refreshed by search and pagination. Verified 355 labels and 230 documented generated images with Flask rendering and byte-identical static responses. Headless Chrome verified hover, focus, Escape, replacement rows and the fallback. Recover by reverting the Aircraft Table preview commit. Signed-in native Windows and installer execution were outside this verification.
