# renovate-config

Qlik OSS configurations for [renovate](https://renovatebot.com/).

Documentation for all options: https://renovatebot.com/docs/configuration-options/

## Usage

Use repository-based presets:

- `github>qlik-oss/renovate-config`
- `github>qlik-oss/renovate-config:groupMinorPatch`

## Exposed presets

### `github>qlik-oss/renovate-config`

Base Qlik OSS preset.

- Extends common Renovate defaults and scheduling preferences
- Adds monorepo grouping rules via:
  - `picassoMono`
  - `nebulaMono`
  - `awMono`
  - `groupMinorPatch`
- Pins development dependencies and applies the `overrides` preset.

### `github>qlik-oss/renovate-config:overrides`

Pins pnpm overrides and disables their routine major, minor and patch updates.

### `github>qlik-oss/renovate-config:picassoMono`

Groups `picasso.js` ecosystem dependencies into one PR group (`picasso.js packages`).

### `github>qlik-oss/renovate-config:nebulaMono`

Groups `nebula.js` ecosystem dependencies into one PR group (`nebula.js packages`).

### `github>qlik-oss/renovate-config:awMono`

Groups `after-work.js` ecosystem dependencies into one PR group (`@after-work.js packages`).

### `github>qlik-oss/renovate-config:groupMinorPatch`

Groups `minor`/`patch`/`pin` updates into one PR group (`minor and patch`) and enables automerge for that group.

## Matching strategy

Monorepo presets use `matchSourceUrls` as primary matching with `matchPackageNames` fallback to keep grouping reliable when source metadata is missing.

## Temporary pnpm overrides

The base preset pins pnpm overrides in `package.json` and `pnpm-workspace.yaml` to exact versions, but disables routine major, minor and patch updates to them. Other update types, such as rollbacks and replacements, remain enabled. Direct dependencies are still updated normally, even if an override has the same package name. Vulnerability alerts can still trigger security updates. Lockfile maintenance cannot update an exact-version override without changing its pin.

Prefer updating the affected parent dependency before adding an override. With pnpm 11, `pnpm audit --fix=update` can update the lockfile without adding overrides. If an override is necessary, keep it as narrow as practical, record the advisory and why it is needed, and review it regularly. Overriding to a different major version can break consumers; check compatibility and run the project's tests.

To check whether an override can be removed, remove it in a branch, run `pnpm install` to re-resolve the lockfile, then run `pnpm audit` and the project's tests. Compare audit results with the baseline and restore the override if it is still needed. Inspect the dependency paths with `pnpm why <package>`; an override can remain necessary even after one parent is updated. This preset does not automatically remove stale overrides.

## Rules

Most of the rules are defaults defined here: https://github.com/renovatebot/presets/tree/master/packages/renovate-config-default
