# Windows build

Target distribution is a per-user x64 Tauri installer. The existing installer is version 0.1.0 at `src-tauri/target/release/bundle/nsis/PARSA OS_0.1.0_x64-setup.exe`; it predates updater support. Rust tools are not available on this session's PATH, so a native release cannot be built here. The installer has not been runtime-checked in this session.

## Signed updates

The desktop source checks for an update when the Tauri window starts and offers a signed update for user approval. Release publishing is configured in `.github/workflows/release.yml` to build the NSIS installer and updater manifest from a dedicated desktop repository. The public endpoint is set to `https://github.com/thatguyPM/parsa-os-desktop/releases/latest/download/latest.json`.

Before publishing:

1. Create an empty GitHub repository named `parsa-os-desktop` under `thatguyPM`, then push this project to it. Do not initialize the new repository with a README or license.
2. A key pair was generated for this machine. The private key is at `%USERPROFILE%\.tauri\parsa-os.key`; the matching public key is already in `src-tauri/tauri.conf.json`. The key has no password. Keep the private file outside the repository, restrict access to it, and back it up securely. A password-protected replacement should be generated before a public production release if stronger at-rest protection is required.
3. Set `TAURI_SIGNING_PRIVATE_KEY` as a GitHub Actions secret using the contents of the private key file. The password secret can remain unset. Never commit the private key or put it in a `.env` file.
4. The project is prepared as version 0.1.1, the first updater-enabled release. Push tag `v0.1.1` after the source and secret are in place; GitHub Actions will build and publish the signed release.
5. Install the 0.1.1 setup file manually over the current 0.1.0 installation. Later signed releases can be offered from inside the app.

The current GitHub web repository is a separate Next.js/PWA project, so the desktop source needs its own release repository. The CI workflow uses Rust stable to build the native Windows installer; native building has not been verified in this environment because Cargo is unavailable.
