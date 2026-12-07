# Stapes

Cross-platform, mobile-safe Obsidian plugin (`id: stapes`, `isDesktopOnly: false`) for tracking **Freshness Status**, monitoring note and inline **Review Window** expirations, auditing vault-wide staleness, and protecting teams with a **Production Copy Guard**.

## Key Features

1. **Note & Inline Expiration Check**:
   - Evaluates YAML frontmatter (`verified_at`, `ttl_days` or `sop_review_days`, `api_version`, `claim_scope`, `owner`) with strict ISO-8601 calendar validation, flagging impossible dates such as `2026-02-30` or negative review windows as **Unresolved** (`UNRESOLVED`).
   - Renders explicit statuses when verification fields are missing or invalid (**Not Stated**, **Unknown**, **Not Applicable**, **Unresolved**) without guessing review windows.
   - Scans **Inline Expiration Check** annotations in Markdown prose while strictly ignoring fenced code blocks (```` ``` ```` and `~~~`) and inline code spans:
     - HTML comments: `<!-- ttl: verified=2026-01-15 ttl_days=30 claim="Stripe v2025 API" -->`
     - Dataview-style inline brackets: `[verified:: 2026-01-15 | ttl:: 30d]` (also supports `verified_at` / `ttl_days`)
     - Inline shorthand: `@ttl(2026-01-15, 30d)` or `@ttl(2026-01-15, 30d, "AWS IAM policy")`
   - **Fail-closed Freshness Status**: if either the note's frontmatter review window or any inline expiration check inside the note is expired, the entire note's status becomes **Expired - Verify Before Act** (`STALE - VERIFY BEFORE ACT`).

2. **Vault-Wide Expiration Radar & Non-Destructive Reports**:
   - Scans Markdown notes across the vault with configurable folder exclusions and optional folder/tag allowlists for engineering wikis and SOPs.
   - Buckets and ranks items by urgency: **Expired** (most overdue first), **Expiring Soon** (soonest expiring first), **Unresolved**, **Not Stated**, **Current**, and **Not Applicable**.
   - Generates `# Stapes Expiration Report` (`stapes_generated_report: true`). Existing user notes that do not carry `stapes_generated_report: true` are never overwritten; a timestamped sibling file is created instead.

3. **Production Copy Guard**:
   - Evaluates both whole-note copies and partial selections to catch expired note-level review windows or expired inline expiration checks overlapping the selection.
   - Running **Copy Verified Note / Selection** on expired content opens a confirmation modal allowing you to cancel, mark the note verified today, copy with an explicit `STALE - VERIFY BEFORE ACT` warning header, or copy raw text anyway.
   - Optional live clipboard copy guard immediately raises a high-visibility notice when copying from an expired note or claim.

4. **Sidebar Radar View & Reading View Status Bar**:
   - Dedicated **Stapes** sidebar view with KPI pills (**Expired**, **Expiring Soon**, **Unresolved**, **Not Stated**, **Current**), filter tabs, live search, clickable jump-to-line inline checks, and an explicit **Mark Verified Today** button (sets `verified_at` to today's UTC ISO date via Obsidian's `processFrontMatter`).
   - Non-intrusive Reading View **Freshness Status** bar and inline expired check highlight badges.

## Commands

| Command ID | Name |
| --- | --- |
| `open-stapes` | Open Stapes |
| `generate-expiration-report` | Scan Vault & Generate Expiration Report |
| `copy-verified-content` | Copy Verified Note / Selection |
| `mark-verified-today` | Mark Active Note Verified Today |

## Compatibility & License

- Works on Obsidian Desktop, iOS, and Android (`"isDesktopOnly": false`, browser/WebView runtime APIs only).
- Copyright (c) 2026 Sean Patrick Casey (FractalKannon). All rights reserved. See [LICENSE](LICENSE) for end-user terms.
