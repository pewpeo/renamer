# Releasing

Releases are built by the [`cd-pipeline`](.github/workflows/cd-pipeline.yml) workflow on macOS.
It produces two artifacts:

- `renamer-rust-<version>` — the standalone CLI binary (`renamer-rust`)
- `Renamer-<version>` — the macOS droplet app built with Platypus (`Renamer.app`)

## 1. Bump the version

Update the package version in `Cargo.toml` (and the matching `renamer-rust` entry in
`Cargo.lock`). For a feature release on `0.x`, bump the minor version (e.g. `0.2.1` → `0.3.0`).

Commit and push to `main`:

```sh
git add Cargo.toml Cargo.lock
git commit -m "Bump version to X.Y.Z"
git push origin main
```

Wait for the `ci-pipeline` workflow to pass on `main`.

## 2. Tag the release

The CD workflow triggers on tags matching `[0-9]+.[0-9]+.[0-9]+`:

```sh
git tag X.Y.Z
git push origin X.Y.Z
```

This runs `cd-pipeline` for the tag. It builds the release binary (`cargo build --release`),
runs `./platybus.sh` to create the app, and uploads the artifacts above.

## 3. Publish the GitHub release

Once the `cd-pipeline` run for the tag has succeeded:

1. Create a new GitHub release for tag `X.Y.Z`.
2. Download the artifacts from that workflow run.
3. Upload the artifacts (the CLI binary and the `Renamer` app) to the release.

Using the GitHub CLI:

```sh
gh run list --workflow cd-pipeline.yml
gh run download <run-id> --dir dist/release
gh release create X.Y.Z dist/release/* --title X.Y.Z --generate-notes
```

If an artifact downloads as a directory (such as the app bundle), archive it first or attach its
contents individually so the release has downloadable files.
