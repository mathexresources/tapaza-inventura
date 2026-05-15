# Airsoft Camp Equipment Tracker

## Output rules (FOLLOW STRICTLY — TOKEN BUDGET MATTERS)
- No preambles, no recaps, no "Here's what I'll do".
- No summaries after edits unless asked.
- Code comments only where logic is non-obvious. No docblocks on trivial methods.
- Don't refactor outside the requested scope. Don't rename things "for clarity".
- Don't re-read files you've read this session unless they likely changed.
- One test per critical path, not per feature. Skip tests for pure-UI presenters.
- Reuse existing helpers/partials; don't duplicate.

## Stack
PHP 8.1+, Nette 3.x, SQLite, Latte, Bootstrap 5 (CDN), HTMX (CDN), AlpineJS (CDN), PHPUnit.
Doc root: `www/`. App: `app/`. DB: `data/camp.sqlite`. Backups: `data/backups/`. Photos: `data/photos/`.
UI = Czech. Code/comments/commits = English.

## Domain
- Season = 1 prep weekend + 9 turnusy (week rotations). One phase active at a time.
- States: `upcoming → active → locked`. Staff can edit during `active`. Admin always.
- Handover = Fri+Sat at turnus end. Walks staff through every record. Sign-off → backup → next phase active.
- Roles: `admin` (everything), `staff` (edit during active phase).

## Equipment storage (3 strategies)
| Type | Strategy |
|---|---|
| gun | per-item record (make, model, internal_code, status, repair history) |
| mag, battery, charger, misc | category + per-phase count (total, broken) |
| mask, glasses, clothing_set | per-phase count only (no categories) |

Statuses: `ok | minor | needs_repair | unusable`.
CZ labels: OK / Drobné závady / Potřebuje opravu / Nepoužitelná.

## Hard rules
- Soft delete only (`deleted_at`).
- CSRF on every form (Nette default — leave on).
- Passwords via `Nette\Security\Passwords`.
- Audit-log every write (table `audit_log`).
- Datetimes UTC in DB, render `Europe/Prague`.
- Mobile-first. Test at 360px width.
- Secrets in `app/config/local.neon` (gitignored).

## Conventions
- Presenters in `app/Presenters/`. Logic in `app/Model/`.
- Latte partials in `app/Presenters/templates/_partials/`.
- Composer scripts: `composer test`, `composer serve`.

## Progress
_(tick as you go)_
- [ ] 1 scaffold · [ ] 2 schema · [ ] 3 auth · [ ] 4 guns · [ ] 5 counts (categorized + simple)
- [ ] 6 phase state machine · [ ] 7 handover wizard · [ ] 8 photos · [ ] 9 export/import
- [ ] 10 auto backups · [ ] 11 audit + repair queue + dashboard · [ ] 12 search/filter/bulk
- [ ] 13 PWA · [ ] 14 seed/deploy
