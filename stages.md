# Claude Code prompt pack — Airsoft Camp Equipment Tracker (token-optimised)

Stack: **Nette + SQLite, Czech UI, responsive web, optional photos.**

## How to use

1. `CLAUDE.md` (Section A) → project root. Claude Code auto-reads it; don't re-state its rules in prompts.
2. Run prompts 1 → 14 in order (Section B). Each is self-contained and short.
3. Review the diff, run tests if any, commit, move on.
4. Token-saving habits below.

## Token-saving habits (read once, apply always)

- **Don't ask Claude Code to "plan first"** for small prompts — it doubles turns. Plan only on prompt 2 (schema) and prompt 7 (wizard).
- **One prompt = one session.** Start a fresh session per prompt so the old context doesn't pile up.
- **`/clear` mid-session** if Claude Code starts re-reading the same files.
- **Reject unsolicited rewrites.** If it touches files outside scope, tell it to revert.
- **Don't ask for explanations.** `CLAUDE.md` already tells it to be terse.
- **Skip "update CLAUDE.md after every prompt"** — do it manually in batches.
- **Tests stay minimal** — one per critical path, not per feature.

---

## Section A — `CLAUDE.md`

```markdown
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
```

---

## Section B — Prompts

### 1. Scaffold

```
Create Nette Web Project skeleton in cwd via Composer.

Deps: nette/database nette/security nette/forms nette/utils latte/latte tracy/tracy
Dev: phpunit/phpunit

Config:
- SQLite at %appDir%/../data/camp.sqlite in common.neon.
- Add data/ + data/backups/ + data/photos/ with .gitkeep. Gitignore *.sqlite, backups/, photos/.
- Bootstrap 5 + HTMX + Alpine via CDN in @layout.latte.
- HomepagePresenter renders "Airsoft tábor — vybavení".
- Tracy dev-only.
- Composer scripts: test (phpunit), serve (php -S localhost:8000 -t www).

Done = `composer serve` boots without errors. No tests yet.
```

### 2. Schema + migrations

```
Plan first: list migration files you'll create, wait for OK.

Then write SQL migrations in migrations/ + MigrationRunner in app/Model/ (tracks applied versions in schema_migrations, runs on boot).

Tables:
- users(id, email UNIQUE, password_hash, display_name, role['admin'|'staff'], created_at, deleted_at)
- seasons(id, name, starts_on, ends_on)
- phases(id, season_id, kind['prep'|'turnus'], idx, starts_on, ends_on, status['upcoming'|'active'|'locked'], handover_completed_at, handover_completed_by)
- equipment_categories(id, equipment_type, name, created_at, deleted_at)  // for mag/battery/charger/misc
- guns(id, make, model, internal_code UNIQUE, notes, status, created_at, deleted_at)
- gun_repairs(id, gun_id, happened_on, description, performed_by, status_after, created_at)
- equipment_counts(id, phase_id, equipment_category_id NULL, equipment_type NULL, total_count, broken_count, notes, updated_by, updated_at)
  UNIQUE(phase_id, equipment_category_id), UNIQUE(phase_id, equipment_type) where category NULL
- audit_log(id, user_id, action, entity_type, entity_id, before_json, after_json, created_at)
- backups(id, phase_id, filename, sha256, created_at)
- photos(id, entity_type, entity_id, path, mime, size_bytes, uploaded_by, uploaded_at)
- handover_progress(id, phase_id, user_id, last_step, updated_at)

Indexes on all FKs + guns(status, deleted_at).
One test: run migrations against in-memory SQLite, assert tables/columns exist.
```

### 3. Auth

```
Implement auth with nette/security.

- Authenticator: load from users table, skip deleted_at. Passwords via Nette Passwords.
- SignPresenter: actions in/out. Login form CZ: "E-mail", "Heslo", "Přihlásit se".
- Rate limit: 5 fails/IP/10min, table-backed.
- BasePresenter: redirect unauth → Sign:in; expose isAdmin().
- UserManagementPresenter (admin only): CRUD users.
- bin/seed-admin.php: if no users, create admin with random 16-char password, print to stdout.
- One test: auth accepts/rejects correctly, deleted users blocked.

Bootstrap login screen, big tap targets, all CZ.
```

### 4. Guns (per-item)

```
GunsPresenter: list, detail, add, edit, addRepair, markStatus.

- List: mobile card layout. Cols: internal_code, make+model, status badge, last repair, quick-status buttons (✓ ⚠ 🔧 ✗).
- Filter: make, status, search (internal_code, notes). Sticky filter bar.
- Add/edit form: make dropdown (seed Lancer, Delta, allow "Other"), model, internal_code (unique), notes, status.
- addRepair: happened_on (today default), description, status_after. Inserts gun_repairs + updates gun status.
- Detail shows repair history.
- Soft delete = "Vyřadit" (admin only).
- Every change → audit_log row.
- PhaseGuard check (from prompt 6) — if not editable, forms read-only + banner "Týden je uzamčen". For now stub PhaseGuard returning true; prompt 6 wires it up.
- HTMX inline quick-status.
- One test: add gun, unique internal_code enforced, repair updates status.
```

### 5. Counts (categorized + simple)

```
Build /vybaveni page with tabs for ALL count-based equipment.

Tabs: Zásobníky, Baterie, Nabíječky, Různé, Masky, Brýle, Sady oblečení.

Categorized types (mag, battery, charger, misc):
- CategoriesPresenter: CRUD categories per type (e.g. "NiMH 9.6V", "M4 mid-cap").
- For each category, equipment_counts row for active phase: total_count, broken_count, notes.
- Counts editor: big +/− buttons (primary), numeric input (secondary), HTMX inline save.
- New category mid-season → count rows created for active phase onward.
- Misc allows free-form names. Seed suggestions: Vysílačky, Plničky, Náhradní hop-up gumičky.

Simple types (mask, glasses, clothing_set):
- Same UI but no categories — one count row per type per phase.

All edits → audit_log. PhaseGuard same as guns.
One test: count update writes to active phase, locked phase blocks staff.
```

### 6. Phase state machine

```
Implement season/phase state machine.

- SeasonPresenter (admin): list phases, transition buttons.
- States: upcoming → active → locked. Exactly one active.
- Transition button label pattern: "Uzavřít <X> a spustit <Y>". Each transition: lock current, activate next, trigger backup (call BackupService — stub for now if prompt 10 not done).
- PhaseGuard service (replace stub from prompt 4): staff editable if active phase OR handover window (Fri/Sat of active turnus). Admin always.
- Phase dates configurable in admin setup screen. Default: prep Sat–Sun before turnus 1; turnusy Sun–Sat; handover Fri+Sat.
- One test: transition path enforced, PhaseGuard blocks staff outside window.
```

### 7. Handover wizard (CORE UX)

```
Plan first: list the screens + state flow, wait for OK.

Build /predavka — step-by-step wizard for handover window.

Order of pages:
1. Each gun (one per page, by internal_code).
2. Each categorized count (mag/battery/charger/misc by category).
3. Each simple count (mask/glasses/clothing).

Each page:
- Big read-only "previous state" panel.
- "Sedí to?" → ✓ Sedí (confirms) | ✏ Upravit (inline edit).
- Guns also: ➕ Přidat opravu/poznámku.
- Progress "Krok N / Total" top.
- "Další" disabled until ✓ or edit.

Resume: handover_progress table per (phase_id, user_id).
End screen: list everything edited this walkthrough (from audit_log), "Předávka dokončena" button → records handover_completed_*, triggers backup, advances phase, clears progress.

Mobile-first, single column, 360px tested.
One test: resume works mid-flow, sign-off transitions phase.
```

### 8. Photos (optional)

```
Optional photo attachments on gun_repairs and equipment_counts.

- Store at data/photos/YYYY/MM/<sha256>.jpg (NOT in DB).
- photos table populated on upload.
- Upload via <input type="file" accept="image/*" capture="environment"> wherever a repair or count is edited.
- Server-side: resize to 1600px long edge, JPEG q80, GD or Imagick (detect). Strip EXIF.
- Display: horizontal thumb strip, tap to lightbox.
- Delete: admin or original uploader within 24h.
- One test: upload writes file + row, resize runs.
```

### 9. Export / import JSON

```
ExportPresenter (admin): "Stáhnout zálohu (JSON)" → zip with:
- data.json (all tables incl. soft-deleted, schema_version at top)
- photos/ (referenced files)
- README.txt

Filename: camp-export-YYYY-MM-DD-HHMMSS.zip.

ImportPresenter (admin):
1. Upload zip.
2. Preview: row counts, schema version check.
3. Choice: "Nahradit celou databázi" or "Sloučit" (skip PK conflicts).
4. Confirm: type "OBNOVIT" to enable submit.

Before any import → auto-snapshot current DB to data/backups/.

One test: export→import roundtrip preserves rows + photos. Schema mismatch rejected.
```

### 10. Auto backups

```
Hook backups into phase state machine.

- On active → locked transition, write zip to data/backups/ as YYYY-MM-DD_phase-<idx>_<name>.zip. Reuse export logic from prompt 9.
- backups row tracks file + sha256 + phase_id.
- Retention: keep all phase backups; keep last 30 ad-hoc admin exports.
- Admin /zalohy: list, download, "Obnovit" (routes to import flow).
- bin/backup-now.php CLI for cron.
- One test: transition writes backup row + file exists.
```

### 11. Audit log + repair queue + dashboards

```
- /audit (admin): paginated audit_log, filters (user, entity_type, date, action), collapsible before/after diff.
- /opravarna (all users): every guns flagged needs_repair/unusable + every count with broken_count>0, grouped by category. One-click "Označit jako opravené" (writes gun_repairs row for guns, decrements broken_count for counts).
- /dashboard (admin homepage): active phase + days remaining, repair queue total, last 10 audit actions, total counts by type, big "Předávka" button when handover window open.
- Staff homepage: active phase, "Předávka" button (when open), "Stav vybavení", "Opravárna".

No tests required for pure-UI screens; one test for repair-queue mark-fixed logic.
```

### 12. Search + filter + bulk ops

```
- Header global search: Enter searches guns (internal_code, model, notes), categories (name), audit_log (entity_id). Results page grouped by source.
- /vybaveni filter chips: "Jen rozbité", "S poznámkami", "Změněné tento týden" — persisted in URL.
- Guns list bulk select: "Vybrat více" toggle (long-press equivalent on mobile). Bulk actions: set status, retire (admin), add same repair note. Audit row per affected gun.
- One test: bulk status writes audit per gun.
```

### 13. PWA polish

```
- /manifest.webmanifest: name "Tábor — vybavení", theme color, 192/512 placeholder icons.
- Service worker caches app shell + last-viewed handover page.
- "Add to home screen" hint once per user post-login.
- Offline screen: "Připojení ztraceno" + retry.
- No automated tests; manual Lighthouse check, note score in commit message.
```

### 14. Seed data + deploy docs

```
A) bin/seed-demo.php — idempotent (wipes prior demo if demo admin exists):
- 1 admin (admin@camp.local) + 4 staff.
- Season for current year, all 10 phases.
- ~30 guns mixed Lancer/Delta, mixed statuses, some with repair history.
- 4 mag types, 3 battery types, 2 charger types, 3 misc types — realistic counts, a few broken.
- Mask/glasses/clothing counts.
- One simulated completed turnus with audit entries.
- Print demo admin creds at end.

B) docs/deploy.md — concise:
- Requirements: PHP 8.1+, SQLite3, GD or Imagick, ~500MB disk, HTTPS proxy.
- Debian 12 VPS deploy: nginx (www/ root, photos/ served direct), PHP-FPM, perms on data/.
- Systemd timer: php bin/backup-now.php daily 03:00.
- Let's Encrypt via certbot (one-liner).
- First-run checklist: migrations → seed-admin → set timezone → configure season dates.
- Recovery: restore from latest data/backups/ zip via /zalohy.

Keep deploy.md under 200 lines.
```

---

## What I dropped vs the verbose version

To save tokens during the build:
- "Read CLAUDE.md first" / "Update CLAUDE.md" boilerplate (auto + manual).
- "Plan before coding" except on prompts 2 and 7 where it matters.
- Multi-test demands → one test per critical path.
- Doc-writing requirements (schema.md, decisions.md, export-format.md) — fold into commit messages if needed.
- Long requirement prose → bullets.
- Merged: old prompts 5+6 → new 5 (same UI pattern), old 12+13 → new 11, old 15+16 → new 14.
- The "Output rules" block at the top of CLAUDE.md does the heavy lifting on terseness — that one paragraph applies to every session.

Expect roughly half the tokens vs. the previous version, both in your prompts and in Claude Code's output.
