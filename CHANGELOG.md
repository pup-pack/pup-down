# Changelog

<!-- markdownlint-disable MD013 (long line) -->
<!-- markdownlint-disable MD024 (repeated sections) -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

### Changed

- Streamlined CHANGELOG.md.

---

## [0.3.0] - 2026-12-30

### Added

- `--version` option.

### Changed

- Updated with pup-up.
- Updated to pup-core v0.7.2.
- Corrected README.md and docs/index.md.
- Expanded CONTRIBUTING.md and linked it from README.md.
- Updated `sit.ps1` and `sit.sh` to stop on type errors.

### Fixed

- Report mistakes such as a wrong `--root` or `--ref` in one clear line
  instead of a traceback.
- sbom action provides inspectable artifacts

---

## [0.2.0] - 2026-08-26

### Changed

- Updated inspection, template handling, and Git-history comparison to use
  the shared `pup-core` 0.2.0 APIs instead of vendored copies.
- Renamed the base exception `PupUpError` to `PupDownError`.
- Simplified `pup-down` tests to focus on command and comparison behavior.

### Removed

- Removed the vestigial local `templates` package (`baseline_utils`,
  `zensical`, and packaged `data/defaults.toml`); template handling is
  provided by `pup-core`.

---

## [0.1.0] - 2026-08-25

### Added

- Read-only comparison of repository scaffolding against canonical templates.
- Automatic repository detection and additive template-layer inference.
- Reporting for current, different, repository-newer, template-newer,
  added, and deleted scaffolding files.
- Git history comparison for determining which differing file was changed
  more recently.
- Canonical template fetching from **pup-pack/templates** with support for
  local template paths.
- Repository-specific template rendering using detected project metadata.
- Existing Zensical template handling and layered template architecture.
- Direct command-line execution with **uvx pup-down**.

---

## Notes on Versioning and Releases

- We use **SemVer**:
  - **MAJOR** - breaking changes
  - **MINOR** - backward-compatible additions
  - **PATCH** - fixes, documentation, tooling
- Versions are driven by git tags.
- Tag `vX.Y.Z` to release.
- Docs are deployed per version tag and aliased to **latest**.

## Release Procedure

Follow these steps when creating a new release.

### Task 1. Update release metadata

1. Update `CITATION.cff`: change `version` and `date-released`
2. Update `CHANGELOG.md`: move from unreleased, add entry, update links
3. Update `pyproject.toml`: update `[tool.hatch.version] fallback-version`

### Task 2. Set Up & Validate

NOTE: These commands will update key project support
files to those maintained by the PUP pack projects
and get the project situated for pushing or releasing.
Informational and suppressed security findings are fine.
To run steps one at a time,
see [CONTRIBUTING.md](./CONTRIBUTING.md).

```shell
# Optional - helps with frequent uvx calls.
$env:GITHUB_TOKEN = gh auth token

# Update supporting files.
uvx pup-up@latest --write

# Run the hooks twice. The first run may fix files. The second must pass.
git add .
uvx prek run --all-files
git add .
uvx prek run --all-files

# Commit. pup-sit stops if there are uncommitted changes.
git commit -m "Update shared files"

# Preview the commands, then get project situated for pushing.
uvx pup-sit@latest
uvx pup-sit@latest --write

# Test the CUSTOM built package.
uvx --from (Get-Item dist/*.whl).FullName pup-down --version
```

If `pup-sit` stops, fix the problem it shows, commit, and run it again.
Optional: Check the docs (CTRL+C to quit).

```shell
uv run python -m zensical serve
```

### Task 3. Commit, push, tag

```shell
git add .
git commit -m "Prepare X.Y.Z"
git push -u origin main
```

Verify actions run on GitHub. After success
the following commands are the equivalent of:

```shell
# git tag vX.Y.Z -m "X.Y.Z"
# git push origin vX.Y.Z
```

```shell
uvx pup-check@latest
if ($LASTEXITCODE -ne 0) { throw "Repository validation failed" }

$version = uv run --no-sync python -c "import tomllib; print(tomllib.load(open('pyproject.toml', 'rb'))['tool']['hatch']['version']['fallback-version'])"
if ($LASTEXITCODE -ne 0 -or -not $version) { throw "Cannot read project version" }

$tag = "v$version"

git tag -a $tag -m $version
if ($LASTEXITCODE -ne 0) { throw "Tag creation failed" }

git push origin $tag
```

### Task 4. Verify Publication

Verify that the GitHub Release and PyPI publication succeeded.
Confirm that PyPI serves the new version.

```shell
uvx pup-down@latest --version
```

## Delete an Incorrect Tag (Only As Needed)

Use only to correct an erroneous tag, not to retry a failed workflow.
Do not reuse versions already published to PyPI or archived by Zenodo.
Do not delete a tag after its version is on PyPI.
Release a new version instead.

```shell
git tag -d vX.Y.Z
git push origin :refs/tags/vX.Y.Z
```

## Links

[Unreleased]: https://github.com/pup-pack/pup-down/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/pup-pack/pup-down/releases/tag/v0.3.0
[0.2.0]: https://github.com/pup-pack/pup-down/releases/tag/v0.2.0
[0.1.0]: https://github.com/pup-pack/pup-down/releases/tag/v0.1.0

<!-- markdownlint-enable MD013 (long line) -->
<!-- markdownlint-enable MD024 (repeated sections) --> -->
