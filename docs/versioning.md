# Versioning Strategy

## 1. Versioning Scheme
This repository uses **Semantic Versioning (SemVer)**: `MAJOR.MINOR.PATCH` with optional pre-release suffixes (`-dev.N`, `-rc.N`).

* **MAJOR:** Incompatible / breaking API changes.
* **MINOR:** New backwards-compatible functionality.
* **PATCH:** Backwards-compatible bug fixes.

## 2. Channels and Triggers

| Git event | Channel | Version format | Published to | Retention |
| :--- | :--- | :--- | :--- | :--- |
| Pull request | none | — | Not published (build & test only) | — |
| Push to `main` | `dev` | `MAJOR.MINOR.0-dev.<run>` (plus floating `dev`) | GHCR (private) | Short (cleaned up periodically) |
| Tag `vX.Y.Z-rc.N` | `rc` | `X.Y.Z-rc.N` (plus floating `rc`) | GHCR + GitHub Pre-release | Until release |
| Tag `vX.Y.Z` | `release` | `X.Y.Z` (plus floating `X.Y`, `X`, `latest`) | GHCR + Docker Hub + GitHub Release | Forever (immutable) |

## 3. Mutable vs. Immutable Names
* **Immutable (never overwritten):** Exact versions (`1.1.0`, `1.1.0-rc.1`, `1.1.0-dev.57`) and Docker digests (`@sha256:...`). Deployments always pin an exact version or digest.
* **Mutable (floating tags):** `dev`, `rc`, `1.1`, `1`, and `latest`. Provided only for human convenience, never for production manifests.

## 4. Release Authority
Only repository maintainers with write permission and approval rights on the `production` GitHub Environment may push `v*` tags and approve production releases.