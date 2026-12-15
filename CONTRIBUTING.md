# Contributing

Thanks for considering a contribution.

## Local Setup

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

## Release Assets

Obsidian releases require these files:

- `main.js`
- `manifest.json`
- `styles.css`

Keep `manifest.json`, `versions.json`, `package.json`, and the Git tag version aligned.

