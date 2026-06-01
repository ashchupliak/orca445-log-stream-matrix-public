# ORCA-445 Log Stream Matrix

Manual QA repository for Orca side-channel log stream validation.

This repo intentionally contains several devcontainer layouts:

root-basic: config at `.devcontainer/devcontainer.json`.
monorepo-service: config at `packages/service/.devcontainer/devcontainer.json`.
dockerfile-case: config builds a local Dockerfile.
content-config: no file lookup is needed; tests pass inline devcontainer JSON.
