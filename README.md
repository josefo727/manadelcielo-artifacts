# Maná del Cielo — Content Artifacts

Versioned Bible content releases for the Maná del Cielo Flutter consumer app.

Each release tag follows the pattern `<source>-<version>` (e.g. `sparv1909-1.0.0`) and carries three assets:

- `bundle.zip` — packaged metadata + per-book JSON files (deterministic, sha256-pinned).
- `bundle.sha256` — integrity check (`sha256sum -c bundle.sha256` works in the unzip dir).
- `manifest-entry.json` — provenance, license, and applied-corrections audit trail.

Produced by the (private) [`manadelcielo-content-forge`](https://github.com/josefo727/manadelcielo-content-forge).

This repository hosts only release assets; it has no source code of its own.
