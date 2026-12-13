# Changelog

All notable changes to the **3-Month Feminine Sculpting & Fat Loss Plan** web application are documented in this file.

## [13.6.0] - 2026-12-13
### Added
- **3-Layer Data Protection & Auto-Recovery Vault:**
  - Added automatic parallel mirroring to **`IndexedDB`** (`FeminineSculptVaultDB`) on every state save (`mirrorStateToIndexedDB`), `navigator.storage.persist()` protection request, and automatic recovery (`tryAutoRecoverFromIDBIfNeeded`) on startup.
  - Added a **Backup & Restore Vault** panel in the Dashboard supporting one-click `.json` export/import (`exportBackupJSONFile`, `handleImportBackupFile`) and portable `FS13_` backup codes (`copyBackupCodeToClipboard`, `restoreFromBackupCode`).
  - Added **Smart Storage Guard** detection (`checkEnvironmentStorageGuard`) for in-app chat browsers (LINE/Facebook) and non-standalone iOS Safari.

## [13.5.0] - 2026-12-13
### Fixed
- **Dashboard Multi-Week Double Check-In Bug:** Replaced cross-week scanning with an explicit `appState.currentWeek` selector (`📆 สัปดาห์ที่ 1–12`) and `recordCurrentWeekDayCompletion()`.
- **Day 5 Single-Leg Glute Bridge Auto-Crop Coordinates:** Added `single_leg_bridge` (`[0.02, 0.21, 0.45, 0.24]`) to `POSE_CROP_MAP` for `images/day5.jpg`.

### Improved
- **Warm, Playful Female AI Coach (`TH` & `EN`):** Tuned speech synthesis pacing (`rate: 0.95`, `pitch: 1.15`), randomized cheering prompts, and 2-second pre-warnings before unilateral side switches.