# Changelog

## [1.4.0] — <RELEASE_DATE> — adapter check and reviewed id addresses

**MINOR — needs filesystem adapter gdrive 2.12.0 / onedrive 2.8.0** (`requires_adapter`, new in this release). Part of the core 4.3.0 batch (plain-path cleanup). Strategy's org reads were already plain paths; this release marks the id addresses that stay and adds the adapter check.

### Upgrade
- **Deploy the filesystem adapter first:** this release needs gdrive 2.12.0 / onedrive 2.8.0. Orgs on an older adapter can't install, upgrade or publish it; members on an older adapter get it once their adapter is updated.

### Changed
- **`collection.json` declares `requires_adapter`** (gdrive 2.12.0 / onedrive 2.8.0).
- **A strategy shared with you opens at the address its pointer gives:** on OneDrive the qualified `id:{item_drive_id}:{folder_id}/...` when `item_drive_id` is non-null, on Google Drive always the bare `id:{folder_id}/...` (the adapter has no qualified form there), and the bare form for older pointers (edit-strategy 1.4.0, manage-opportunities 1.3.0, manage-sources 1.3.0, run-briefing 1.3.0, strategy-review 1.3.0, share-strategy 1.4.0). Since gdrive 2.11.4 a stat returns a Shared Drive's id, so the qualified read would fail on Google Drive for a strategy still in a member space on the org drive.
- **Adapter check.** The six tasks above start with core 4.3.0's adapter check: on an adapter older than gdrive 2.12.0 / onedrive 2.8.0 (or an unreadable `adapter.json`) they stop before reading anything from the org and ask the member to say `@ai:update`.
- The id addresses that stay (the shared strategy folder in the owner's space, and the bare fallback for older pointers) carry developer preflight Check 22's `check22-allow` marker, so Check 22 shows only reviewed lines.

## [1.3.1] — 2026-10-17 — standards.md citations re-pointed

Pairs with core 4.1.0 (CI-013, strategy#1 by Kallista Salak): create-strategy 1.1.3, edit-strategy 1.3.1, manage-opportunities 1.2.1, manage-sources 1.2.1, run-briefing 1.2.1, share-strategy 1.3.1, strategy-review 1.2.1, `collaborative-acls.json` and the collection setup cite core `runtime-reference.md` instead of the retired `standards.md`. No behaviour change.

## [1.3.0] — 2026-10-02 — Sharing through the core permission-changes procedure

**MINOR — requires agent-index-core 3.32.0.** Part of retiring the permission-change-helper (design record: `/shared/projects/core-improvements/artifacts/retire-permission-helper-*.md`).

### Changed
- **`share-strategy` 1.3.0, `edit-strategy` 1.3.0** — grants and removals go through core `internal/permission-changes.md`. The owner sees the exact table and confirms it in chat (removals one at a time), and each change is applied and verified under the owner's credentials. No helper binary, review page or outcome file.
- **Recipients outside the org are allowed.** Owners can share with any email address. The table flags it **outside your org**. Previously unregistered people couldn't be granted.
- **`share-strategy` records access only after verification.** `shared: true`, the `collaborators` list, the pointer, the changelog event and the confirmation are all written after the gate and name only satisfied grants. `partial` → pointer with only the satisfied grants.
- **`share-strategy` `none` no longer abandons the share.** When no grant is satisfied (including a cancelled table), the remote copy is left untouched, no pointer is written, and the member is told it isn't shared. Re-running resumes: an existing slug folder with no pointer is picked up (re-stat, reuse `folder_id`/`item_drive_id`, re-copy changed files) instead of halting as a slug collision. (Replaces the `abandoned-share` marking and the incorrect note that members can't delete the copied folder.)
- **`edit-strategy` access changes are owner-only**, even when a non-owner proceeds with content edits. Access changes are a first-class branch of the change step with the full recipient rules; the procedure targets the pointer's `folder_id` (never the composite anchor form); the pointer is overwritten once, after the gate (title-only changes stay ungated).
- **`edit-strategy` scope:** added grants → scope from a fresh `aifs_get_permissions` read (never replaced with this run's rows); after removals, `scope`/`collaborators` are recomputed from a fresh read and `scope: "revoked"` is set only when no explicit grants other than the owner remain. Frontmatter and manifest now declare its pointer writes (`produces_shared_artifacts: true`, `reads_from`/`writes_to`).
- **`create-strategy` 1.1.2** — wording.
- **Collection setup 1.0.3** and README — minimum core raised to 3.32.0. ROADMAP current version updated.
- **Manifest sync** — `share-strategy` `reads_from`/`writes_to`, and `manage-sources` / `run-briefing` `external_dependencies` now match their frontmatter.

### Removed
- Dependency on the `permission-change-helper` skill and binary.

## [1.2.0] — 2026-06-28 — Release C.1.3: crossdriveread

### Fixed
- **`crossdriveread`** — `share-strategy` captures `item_drive_id` from `aifs_stat`'s `drive_id` into the discovery pointer; readers (`edit-strategy`, `strategy-review`, `manage-sources`, `run-briefing`, `manage-opportunities`) open strategies shared to them via the cross-drive anchor `id:{item_drive_id}:{folder_id}/...` (bare-anchor fallback). Fixes opening a strategy held in another member's personal OneDrive. Requires onedrive adapter 2.3.0+; harmless on gdrive.

## [1.1.4] — 2026-06-06 — fleet docs hygiene (post-audit sweep)

### Fixed (docs only)

- README Version stanza corrected (was stale at 1.0.2; content was already current with the owned-content model).
- All capability manifests re-stamped with the correct `collection_version` (preflight Check 2 compliance).

## [1.1.3] — 2026-06-05

### Changed

- **Hard gate amended (share-strategy 1.1.3, edit-strategy 1.1.2):** pointer writes proceed on the
  outcome file reporting `applied` OR — when the file is missing or carries a page-lifecycle value
  (`terminated`/`page_closed`) despite a confirmed Accept — an independent `aifs_get_permissions`
  read confirming every requested grant. Encodes the §3-C finding (bug `20260605-62a14c43`): helper
  ≤0.4.0 raced page-close when writing outcome files; 0.4.1 fixes the race (outcome persisted the
  moment apply completes), and the verification fallback is retained as defense in depth.

---

## [1.1.2] — 2026-06-04

### Changed (prose only — companion to core 3.9.0 My Drive member spaces)

- Member space is now the owner's `Agent-Index-Private` folder in **their own My Drive** (core
  3.9.0): share-strategy About/Step 1 updated — the owner OWNS the folder, which is what makes
  owner-applied grants possible (closes finding **F12**: Shared-Drive folders can only be shared by
  drive Managers, so 1.1.0/1.1.1 sharing failed at the owner's Accept with "insufficient
  permissions").
- `member_folder_id` self-provisions (`@ai:update` Migration 2 / `@ai:member-bootstrap`); the
  admin-backfill halt message is retired.
- Soft-delete nuance: pointers (Shared Drive) always overwrite-never-delete; content in the owner's
  My Drive is owner-deletable but archive-marking is preferred.
- No mechanics changes: anchors, bare-ID helper specs, outcome-gated pointers all as in 1.1.1.
  **Requires agent-index-core 3.9.0+** (`agent_index_min_version` bumped). share-strategy → 1.1.2,
  create-strategy → 1.1.1.

---

## [1.1.1] — 2026-06-04

### Fixed (from test-plan §3 live run on testproduction)

- **Helper specs now use the bare `id:{folder_id}` resource form** (the exact strategy folder's Drive ID, captured via `aifs_stat` at share time) instead of `id:{member_folder_id}/strategies/{slug}/`. permission-helper-go ≤0.3.0 rejected ALL id-anchor resources (`resource must be a string starting with "/"`), so v1.1.0 sharing could never apply a grant; 0.4.0 accepts the bare-ID form only. Granting the precise folder is also the least-privilege surface. **Requires permission-helper-go 0.4.0+.**
- **Pointer writes hard-gated on the helper outcome file** reporting `"outcome": "applied"` (share-strategy step 4→5; edit-strategy access changes). The §3 run wrote pointers on assumed success while every grant had been rejected — leaving discovery records advertising access that didn't exist. `partial_failure` now writes the pointer with only the applied grants.

---

## [1.1.0] — 2026-06-03

### Changed — owned-content sharing model (replaces the shared-directory model)

- **Shared strategy content now lives in the owner's private member space**, not under `/shared`. `share-strategy` copies the local strategy to `id:{member_folder_id}/strategies/{slug}/` (ID-anchor addressing, adapter 2.5.0+) and applies **per-person grants** via `permission-change-helper` (owner Accepts): *share with X* = X reader; *make X a collaborator* = X writer; *share with the org* = `all@{domain}` reader on that one strategy folder. Nobody else can see it. (Fixes the non-admin share/collaborate failure from the cross-collection access audit, same class as `20260531-8d20ea22`, with least-privilege instead of an org-wide writer grant.)
- **Discovery via pointer index.** Each shared strategy writes one pointer JSON to `/shared/strategies-index/{owner_hash}-{slug}.json` (type/owner/owner_hash/slug/folder_id/scope/title/shared_date). Tasks open shared strategies at `id:{folder_id}/...` from the pointer. The old `{shared_strategies_path}` directory and `strategies-manifest.json` are **retired** — no shared manifest exists in 1.1.0+ (this also removes the concurrent-manifest-write risk).
- **Soft-delete/unshare conventions** (core standards): members can't trash on Drive; unshare = revoke grants via helper + overwrite pointer `scope` to `"revoked"`; archive = mark `status: archived` in the strategy frontmatter. Never delete pointers or remote files.
- All capability tasks (`create-strategy`, `edit-strategy`, `share-strategy`, `run-briefing`, `strategy-review`, `manage-sources`, `manage-opportunities`) reworked: anchor-based tool selection (local private → native tools; own shared → `id:{member_folder_id}/...`; shared-with-you → pointer index → `id:{folder_id}/...`), manifest-update steps removed, creation is always private (share-right-away hands off to `share-strategy`).

### Added

- **`collaborative-acls.json`** (collection root) — single grant: `all@{domain}` **writer** on `/shared/strategies-index/` (the pointer index only — never strategy content), provisioned at install via `install-collection` Step 5.5.
- `setup/collection-setup.md` Setup Completion now creates `/shared/strategies-index/` (placeholder README) so the Step 5.5 grant can apply.

### Removed

- `shared_strategies_path` setup parameter and `strategies-manifest.json` initialization. Upgrading admins: delete the `shared_strategies_path` response; previously shared strategies should be re-shared by their owners (content relocates to their member space); the old `/shared/strategies/` directory can then be archived.

### Requirements / Notes

- **Requires agent-index-core 3.8.0+** (`member_folder_id` in members-registry/member-index) and **filesystem adapter 2.5.0+** (ID anchors, `stat.id`). Ships as part of the coordinated core 3.8.0 / adapter 2.5.0 release.
- **Admin actions after upgrade:** run the upgrade interview (collection-setup) → ensure `/shared/strategies-index/` exists → `install-collection` Step 5.5 applies the index grant (interactive helper Accept). Backfill `member_folder_id` for existing members per core 3.8.0 CHANGELOG.
- Capability versions: all seven tasks + the tutorial skill 1.0.2 → 1.1.0; `collection.json` 1.0.3 → 1.1.0; manifests reconcile on members' next `apply-updates`.

---

## [1.0.3] — 2026-04-19

### Added
- **Natural language trigger phrases in `collection.json`.** API entries now include trigger arrays that map conversational phrases to capabilities, powering the routing layer introduced in agent-index-core 3.0.5. Members can say things like "create a strategy" or "run my briefing" instead of using `@ai:` alias syntax. Triggers are customizable per-member via `routing.json`.

---

## [1.0.2] — 2026-03-31

### Changed
- Clarified sharing model description in README: private strategies now explicitly noted as local workspace (`members/{hash}/strategies/`, native file tools), not remote. Aligns with tool-selection guidance already present in task workflows.

---

## [1.0.1] — 2026-03-26

### Changed
- Version bump for infrastructure alignment (see 1.0.0 changelog below).

---

## [1.0.0] — 2026-03-25

Initial release.

### Infrastructure Alignment — Remote Filesystem Migration

Aligned with agent-index v2.0.0 remote filesystem architecture. No functional changes to strategy workflows.

**Breaking:** Requires `agent_index_min_version: 2.0.0`. Remote filesystem access via `aifs_*` tools must be available for shared strategy operations.

- Updated `agent_index_min_version` in `collection.json` from `1.0.0` to `2.0.0`
- Added `reads_from` and `writes_to` paths to `share-strategy.md` (was `null` despite `produces_shared_artifacts: true`)
- Updated `collection-setup.md` prerequisites and parameter descriptions to reference remote filesystem and `aifs_*` MCP tools
- Added tool selection guidance to all task workflows: private workspace operations use native Read/Write tools; shared strategy operations use `aifs_*` MCP tools (`aifs_read`, `aifs_write`, `aifs_exists`)
- Updated `share-strategy.md` workflow steps with explicit `aifs_exists`, `aifs_read`, `aifs_write` references for shared space operations
- Updated manifest operations (`strategies-manifest.json`) across all relevant tasks to specify `aifs_read`/`aifs_write`
- Updated `README.md` sharing model section to reference remote filesystem access via `aifs_*` MCP tools
- Updated `strategy-tutorial.md` to reference "remote filesystem" instead of "filesystem"
