# MigraLint Privacy Policy

**Effective Date:** Version 1.0.0  
**Plugin:** MigraLint (`com.hagalistudio.migralint`)  
**Vendor:** HagAli Studio (`https://aligah94.github.io`)

## 1. Zero Data Collection & Zero Network Egress

**MigraLint collects zero personal data, zero source code, zero SQL or schema contents, zero usage analytics, and zero crash telemetry.**

- **100% Offline Execution:** All lexing, static rule evaluation, dialect detection, quick-fix planning, project scanning, and report exports (`SARIF 2.1.0` and `Markdown`) run strictly locally on your machine inside your JetBrains IDE JVM.
- **Zero Network Calls:** MigraLint contains no HTTP clients, no telemetry SDKs, no remote license servers, no external API endpoints, and no background update checkers.
- **Zero Third-Party Sharing:** Because no data ever leaves your workstation, no data is transmitted to, stored by, or shared with HagAli Studio or any third party.

## 2. Local IDE Storage

MigraLint stores only minimal local project preferences using the standard JetBrains IDE `PersistentStateComponent` storage (`migralint.xml` inside your project's `.idea/` directory):
- Your selected SQL dialect override (`Auto`, `PostgreSQL`, `MySQL`, or `SQLite`);
- Your opt-in preference for the Pre-Commit Advisory Check checkbox (`true` or `false`).

Exported SARIF 2.1.0 and Markdown reports are written only to the local file path you explicitly choose in the IDE Save dialog.

## 3. Advisory Static Tool Notice

MigraLint is an advisory static analysis tool provided **"AS IS"** without warranty. Please review [EULA.md](./EULA.md) for license and liability terms.

## 4. Contact

For privacy inquiries regarding MigraLint, contact HagAli Studio via `https://aligah94.github.io`.
