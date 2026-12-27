# Changelog

All notable changes to the LinkHarbor extension.

## [1.5.2] - 2026-12-27

### v1.5.1 → v1.5.2 Diff

**Moving a section group between columns (edit mode)**
- v1.5.1: The thin divider line between columns was the only place to hover to send a held section group into another column; empty column space did nothing, so you had to pixel-hunt for the tiny line
- v1.5.2: The whole area of every column (empty columns included, plus gaps around sections) accepts the held group; the target column lights up while hovered and the group moves when released

**Preview of where a group lands**
- v1.5.1: No visible preview of the landing spot — the drop marker hung outside the section box and was clipped, so reordering a group inside the same column showed nothing
- v1.5.2: A bright insertion line (drawn outside the section box so it cannot be clipped) shows exactly where the held group will land — both across columns and when reordering inside the same column

## [1.5.1] - 2026-11-26

### v1.5 → v1.5.1 Diff

**Favicon loading**
- v1.5: Favicons decoded eagerly on render, including off-screen cards
- v1.5.1: Favicons use `loading="lazy"` — only visible cards decode (minor memory win on large boards)

**Debounced setting writes (theme/background/dividers/language)**
- v1.5: Closing the tab within 300ms of a setting change silently dropped the pending write (flush cleared the timer without writing)
- v1.5.1: The pending value is kept and written on flush (tab close, save, cancel, import)

## [1.5] - 2026-11-26

### v1.4 → v1.5 Diff

**Link behavior**
- v1.4: Clicking a shortcut opened in a new tab (`target="_blank"`)
- v1.5: Clicking a shortcut opens in the same tab (`target="_self"`) — replaces the new-tab page

**Favicon loading**
- v1.4: Used `chrome.runtime.getURL('/_favicon/...')` with `favicon` permission — worked
- v1.5: Unchanged — same approach, same permission

**192.168.x addresses**
- v1.4: All http(s) URLs allowed (no blocklist existed)
- v1.5: 192.168.x still allowed — blocklist only covers 10.x, 172.16-31.x, 127.x, 169.254.x, 100.64-127.x, 198.18-19.x, loopback/link-local IPv6, and reserved hostnames

**Security: Content Security Policy**
- v1.4: No CSP (default unsafe-inline allowed)
- v1.5: Added MV3-compliant CSP: `script-src 'self'; object-src 'none'; style-src 'self' 'unsafe-inline'`

**Security: URL blocklist**
- v1.4: Basic protocol check only (http/https)
- v1.5: Comprehensive blocklist — localhost, private IPs, IPv6 loopback/link-local, reserved hostnames (.local, .internal, .test, .example, .invalid, .localhost); dead entries removed (chrome://, about:, file:// — unreachable after protocol check)

**Storage writes**
- v1.4: Every setting change (theme, background, dividers, language) wrote immediately to storage
- v1.5: Debounced 300ms — batches rapid changes; flushes on save, cancel, import, and tab close (`beforeunload`)

**Performance: Caching**
- v1.4: Favicon URL recomputed on every render; column assignment recalculated every render
- v1.5: Favicon URLs cached (Map, includes negative results); column assignments memoized (50-entry LRU keyed by section columns + count)

**Accessibility: Keyboard reorder (edit mode)**
- v1.4: Drag-and-drop only (mouse)
- v1.5: Added keyboard shortcuts (hold Alt):
  - Alt+Up/Down — move card up/down within section
  - Alt+Shift+Left/Right — move card to previous/next section
  - Alt+Up/Down on section title — move section up/down
  - Focus preserved after each move

**Drag-and-drop: Section ↔ Column divider**
- v1.4: Sections draggable only within/above/below other sections; moving across columns required drag to section in target column
- v1.5: Divider lines between columns are drop zones — drag section onto divider, drop left/right half to move to that column; visual feedback on divider

**Section reorder side-effect**
- v1.4: Keyboard section reorder kept pinned `column` values (layout didn't rebalance)
- v1.5: Keyboard section reorder clears `column=undefined` on moved sections → auto-rebalance via `computeAssignments`

**Code health**
- v1.4: No automated tests
- v1.5: 29 unit tests (`tests/utils.test.js`) covering URL normalization, blocklist, state sanitization, column assignment, core utilities
- v1.5: `AUDIT.md` — full codebase audit with prioritized findings

### Files Changed
- `manifest.json` — version 1.5, CSP, favicon permission
- `newtab.js` — all logic changes above
- `newtab.css` — divider drop target styling (`.column-divider.drop-target`)
- `tests/utils.test.js` — unit test suite (new)
- `AUDIT.md` — codebase audit report (new)

## [1.3] - 2026-11-01

### Removed
- Type-to-filter search entirely: the search input, card index, filtering and open-first-match handlers are gone from the markup, styles and script.
- Per-card colour controls and state.
- Move-to-section select and card move up/down/top/bottom buttons.
- Mobile/touch reordering affordances.

### Added
- Section-level card sizing (+/- 15px, 70–300).
- Section colour tint.
- Drag handles with insertion indicators.
- Empty-state welcome panel with a “Start editing” action.
- URL-first shortcut creation in both the add form and the card editor.
- Automatic title suggestions from the domain (brand map first, then hostname heuristic), stopping once the title is edited manually.
- Import validation: 1 MB size cap, MIME/extension checks, FileReader error handling, schema sanitisation and URL normalisation.
- Cross-tab storage sync through `chrome.storage.onChanged`, with a `localStorage` fallback.
- Schema versioning (`version: 3`) plus legacy state migration.
- Backward-compatible import for old `columns`/`dividerCount` exports, preserving column placement.
- Toast error styling, assertive error announcements, reduced-motion support and consistent `:focus-visible` rings.

### Fixed
- Drag-and-drop state desync: reorders are applied to state first, then re-rendered, with focus restoration.
- Section and card dragging is handle-only, so titles and edit inputs stay usable.
- Save failures are reported without leaving edit mode or losing the draft.
- User-supplied text is no longer inserted as HTML; URLs are restricted to http(s) and hostnames are validated.
- Focus and scroll no longer jump after a reorder.

### Changed
- All relocation is drag-and-drop only; card/section move buttons and select removed.
- Card deletion is immediate; the confirmation dialog remains for sections and for discarding unsaved edits.
- Section titles are text inputs in edit mode and plain text in view mode.
- Manifest version/description updated; marked as Manifest V3 with `storage` and `favicon` permissions.
- i18n is centralised through `data-i18n` attributes for English and Turkish.
- Desktop-only UI: removed mobile/touch affordances.

### Files
- `manifest.json`
- `newtab.html`
- `newtab.css`
- `newtab.js`
