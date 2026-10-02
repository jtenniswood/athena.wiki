# Update the Hermes Desktop renderer

Athena uses the web renderer from `apps/desktop` and shared code from
`apps/shared` in the official
[`NousResearch/hermes-agent`](https://github.com/NousResearch/hermes-agent)
repository. The exact upstream commit is pinned in Athena's `flake.lock` and is
used by Docker, development, and Nix builds. Updating this pin can require
changes to Athena's browser bridge, overrides, dependencies, or compatibility
checks.

This guide is for developers updating Athena's renderer. It does not update the
separately running Hermes Gateway.

## 1. Prepare a clean branch

Start from the latest `origin/main` on a clean `codex/*` branch or a fresh
worktree. A fresh checkout avoids stale generated renderer links. Do not edit
`apps/desktop/` or `apps/shared/`; those sources are fetched from upstream.

## 2. Choose and compare a release

Choose a release from the official
[Hermes Agent releases](https://github.com/NousResearch/hermes-agent/releases)
page. Resolve its tag to the full 40-character commit SHA. Record the currently
pinned revision:

```sh
node scripts/renderer.mjs --revision
```

Review the upstream changes from the current revision to the selected release:

```text
https://github.com/NousResearch/hermes-agent/compare/<current-sha>...<release-sha>
```

Use the release tag's commit, rather than an unpinned branch head, so the
version being reviewed is the version being proposed.

## 3. Pin the exact commit

Ask Nix for the source metadata at the chosen commit:

```sh
export RENDERER_REVISION="paste-the-40-character-commit-sha-here"
nix flake metadata --json --no-write-lock-file \
  "github:NousResearch/hermes-agent/$RENDERER_REVISION" \
  > /tmp/hermes-renderer-metadata.json
```

Update only `nodes.hermes.locked.rev`, `narHash`, and `lastModified` in
`flake.lock` using the metadata returned by that command. Keep the declared
input and every other lock entry unchanged. Confirm the locked `rev` exactly
matches `RENDERER_REVISION`.

## 4. Fetch sources and inspect compatibility

Fetch both renderer source trees and install dependencies from the committed
lockfile:

```sh
pnpm prepare:renderer
pnpm install --frozen-lockfile
```

Review the renderer diff and run the compatibility report:

```sh
pnpm check:upstream
```

For each changed or missing compatibility contract, check whether Athena's
adapter or browser transform still preserves the intended behavior. Make
repairs in Athena-owned code, such as `apps/web-desktop/`, its bridge and
overrides, Vite configuration, or dependency manifests. Add focused regression
coverage for confirmed behavior changes. Never modify the fetched renderer
sources or change fingerprints merely to clear a report.

## 5. Verify and open a pull request

Run the checks relevant to the change:

```sh
pnpm typecheck
pnpm test:foundation
pnpm build
pnpm check:renderer
pnpm check:compatibility-registry
```

Exercise the affected browser workflows when possible. Include gateway smoke
testing when the change affects gateway integration. Report checks that could
not be run. Open a PR with the release, tag, commit, upstream comparison,
integration fixes, and verification results. Do not merge or deploy as part of
the renderer update work.

The repository also has a GitHub Actions proposal workflow. Its manual dispatch
can create a proposal with protected auto-merge, and a merge to `main` publishes
an image. Read the [upstream update runbook](https://github.com/jtenniswood/athena/blob/main/docs/upstream-updates.md)
before using that workflow; a normal request to prepare a review PR does not
require dispatching it.
