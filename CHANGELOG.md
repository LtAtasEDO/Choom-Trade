# Changelog

## 1.0.6 — 2026-12-09

- Gated `DialogV2` to Foundry VTT v13+ (`game.release.generation >= 13`) so Foundry v12 uses native V1 `Dialog` without hitting v12's early `DialogV2` quirks.
- Clamped `DialogV2` width and top offset to the viewport on smaller displays.
- Locked `.ct-banner h2` to `Arial, Helvetica, sans-serif` with `border: 0` and `font-weight: 900` so Foundry v13 heading rules do not override the banner title.
- Updated `module.json` (`verified: "13.351"`, added `"readme": "README.md"`) and cleaned up `README.md`.
  
## 1.0.5 — 2026-12-08

- Added Foundry VTT v13 and Cyberpunk RED Core 0.93.0 compatibility while preserving Foundry v12 support.
- Added `getHeaderControlsApplicationV2` support so the **Trade** action appears on CPR 0.93.0's `ActorSheetV2` character sheets.
- Prevented upgrade duplication on transferred weapon, armor, clothing, gear, and cyberware bundles by relinking `installedItems.list` after creation and stripping stale `cprInstallTree` flags.
- Excluded loaded ammunition from transferred weapon bundles so shared ammo stacks are not duplicated and loaded rounds return cleanly to the sender.
- Passed explicit CPR creation and deletion options during transfers and rollbacks to prevent unintended auto-stacking and maintain exact rollback safety.
- Migrated the Choom Trade window from legacy `Dialog` to `DialogV2` (with v12 fallback) to eliminate Foundry v13 deprecation warnings.

## 1.0.4 — 2026-09-01

- Added explicit attribution and licensing acknowledgement for the Font Awesome Free `fa-handshake` interface glyph supplied by Foundry VTT at runtime.
- Documented `assets/choom-trade.webp` as Lt Atlas's modified and recolored derivative of SVG Repo Handshake asset #352785, released under CC0 1.0 Universal.
- Added `THIRD_PARTY_NOTICES.md` and a matching README section.
- No interface, inventory-filtering, or transfer-transaction behavior changed.

## 1.0.3 — 2026-08-13

- Replaced the generated helper Macro's leather bag icon with the bundled `choom-trade.webp` handshake artwork.
- Automatically migrates the legacy leather bag icon on an existing Choom Trade world Macro while preserving custom Macro icons.
- Kept all eight inventory category buttons, including **Chrome**, on one line at the standard dialog width.

## 1.0.2 — 2026-08-02

- Replaced the light-grey exchange body with a unified near-black background and subtle cyan grid accents.
- Added Armor and Clothing inventory categories.
- Allowed armor and clothing in the **Owned** or **Carried** state to be transferred.
- Protected armor and clothing in the **Equipped** state in both the player UI and GM-side validation.

## 1.0.1 — 2026-08-02

- Improved sender and recipient selector contrast and standardized their typography.
- Reworked category, Send, and Close buttons into a consistent yellow/cyan industrial style.
- Increased the readability of search placeholder and protected-item guidance text.
- Preserved the v1.0.0 transfer rules and transaction behavior unchanged.

## 1.0.0 — 2026-08-02

- Added direct player-to-player inventory transfers through an active-GM broker.
- Added character-sheet **Trade** button, world Macro, search, category filters, and stack quantities.
- Added exact installed/uninstalled cyberware detection using the Actor installation tree.
- Protected armor, clothing, lifestyles, installed chrome, and intrinsic attack entries.
- Added complete transfer of weapon attachment bundles, rollback protection, and public chat receipts.
