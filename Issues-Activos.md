# Issues Activos - Servicio Core

## #23: Refactor Documentation and Bump Version to 0.0.3
**Creado:** 2025-07-04T09:50:47+00:00

**Labels:** documentation, enhancement

## Summary

This issue covers a significant update to the project's documentation system and versioning.

## Changes

- **Added a new GitHub Actions workflow (`.github/workflows/generate-docs.yml`)** to automate the generation and deployment of documentation to GitHub Pages.
- **Updated the `pom.xml`:**
    - Incremented the project version to `0.0.3`.
    - Updated the Java version to `24`.
- **Updated `CHANGELOG.md`** with the details of the `0.0.3` release.
- **Added new Mermaid diagrams** for the documentation (`arquitectura-general.mmd`, `flujo-principal.mmd`, `ciclo-de-vida-entidad.mmd`).
- **Removed the old documentation system**, including the `pages.yml` workflow, Jekyll configuration, and associated scripts.

## Commits

- `125f3f4`
- `6737ad7`
- `043cb1a`
- `dd6e3b9`
- `a107464`

---

