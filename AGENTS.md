# Agent instructions

Before editing anything, open and apply the [agent instructions and working agreement](https://github.com/MaudeCode/.github/blob/main/REPOSITORIES.md#agent-instructions).
This file adds only what is local to this repository.

Kanvil project `XIONS` uses the following scopes.

- `catalog` covers reviewed Ion definitions, validation, packaging and signed publication.
- `site` covers the public Ions directory and its static pages.
- `tooling` covers CI, workflows, scripts and repository documentation.

Run `pnpm install --frozen-lockfile` and `pnpm check`. Enable the hook with
`git config core.hooksPath .githooks`. Read [the testing guide](docs/testing.md) before changing tests.

Keep private signing keys out of the checkout. Use synthetic inputs and disposable keys for validation.
