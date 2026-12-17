# Uchyoba — Redesign 3.0

This package is a full visual refresh of the existing hybrid iOS app.

## What changed
- Reworked visual system across Dashboard, schedule, tasks, notes, exams, progress, subjects, search and settings.
- Added consistent light/dark theme tokens and updated cards, forms, lists, controls and navigation styling.
- Fixed initial navigation rendering so the secondary home tabs are hidden on first launch of the Dashboard.
- Increased content clearance for the persistent bottom navigation and iPhone safe area.

## Compatibility intentionally preserved
- Bundle identifier: `ru.arman.uchyoba`
- Main local data key: `uch_v2`
- IndexedDB photo store: `uch_photos`
- Existing Swift / WKWebView bridge and native source files
- Existing Widget source, project configuration and GitHub Actions workflows
- Existing unsigned IPA export workflow; sign the IPA using your usual GBox process.

## Build
1. Upload the contents of this package to your existing `redesign` branch, preserving the folder structure.
2. Run the existing `iOS ipa` GitHub Actions workflow on `redesign`.
3. Download the generated IPA artifact.
4. Sign it in GBox using your own signing setup and install it on your iPhone.

## Validation performed
- JavaScript syntax checked with `node --check`.
- HTML parsed successfully with Python's HTML parser.
- Confirmed the existing local storage key and primary screen element IDs remain present.

A full Xcode/iOS build and on-device regression test still need to be run by GitHub Actions and on the target iPhone.
