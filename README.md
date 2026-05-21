# ServarFit — Releases

This repository hosts **public release artifacts** for the **ServarFit** ERP (Electron desktop app for academia management).

## What lives here

Only published assets:

- `ServarFit-Setup-X.Y.Z.exe` — Windows NSIS installer (x64)
- `latest.yml` — release manifest with SHA-512, consumed by `electron-updater`

## What does NOT live here

- Source code (kept private at `github.com/Dev-3rick/servarfit`)
- Build configuration
- Issue tracker (closed — open issues on the private source repo)

## Why is this public?

The `electron-updater` client embedded in ServarFit needs to fetch `latest.yml` without authentication. Hosting binaries publicly avoids shipping a Personal Access Token to every customer machine.

## Are the binaries safe to redistribute?

**No.** Every installer is protected by an **Ed25519 license key** (see `tools/license-gen/` in the private source repo). Installing without a valid, signed license — bound to the customer's CNPJ and `versaoMax` — leaves the application in a non-functional state. Pirated copies will not activate, will not connect to the cloud, and will not unlock multi-tenant features.

## How releases are produced

A GitHub Actions workflow in the private source repo (`.github/workflows/release.yml`) builds the installer on `windows-2022`, signs the manifest, and uploads here via `electron-builder --publish always`. Cross-repo publish requires a Personal Access Token stored as the `GH_PUBLISH_TOKEN` secret on the source repo.

Operator runbook: see `docs/RELEASE-PROCESS.md` in the source repo.

## Contact

Erick Henrique — erickhenrique.rg@gmail.com
