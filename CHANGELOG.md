# Changelog

## Unreleased
- Derive the dashboard's displayed date and 90-day season progress from the system date.
- Correct progress notes to reflect the existing Tauri shell and installer artifact, and distinguish artifact presence from verified runtime behavior.
- Add signed in-app update checks with a user-approved install/restart prompt and a GitHub Actions Windows release workflow.
- Prepare desktop version 0.1.1 and point its updater endpoint at the dedicated `parsa-os-desktop` release repository.
- The user's installed 0.1.0 app still needs a manual upgrade to 0.1.1; release automation needs the public repository and GitHub signing secret before it can run.
