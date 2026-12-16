# Architecture

Target: Tauri 2 shell (React + strict TypeScript + Vite) with Rust domain commands and SQLite in the Windows user data directory. Frontend components call a typed application service; Rust validates payloads, applies transactional domain operations, and accesses SQLite through parameterized queries. Migrations are versioned, foreign keys enabled, and backups precede destructive changes.

The current environment has Node.js 22 but no `cargo` or `rustc`; therefore this initial foundation cannot yet be packaged as a native app. The UI should remain separable from the future Tauri adapter. No network service is required for core use.
