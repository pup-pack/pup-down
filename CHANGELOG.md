# Changelog

<!-- markdownlint-disable MD024 -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

### Changed

- Updated with pup-up.
- Updated to pup-core v0.4.0.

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

Recommended on Windows. Keep tools updated and check Markdown (requires extra tooling).

```shell
git update-git-for-windows
uv self update
uvx pup-clean@latest
uvx pup-clean@latest --delete
npx markdownlint-cli2 --fix

# check complexity; no output is good C or below is good
uvx radon cc src -s -a -n C
uvx radon cc src -s -a
uvx radon mi src -s
```

Required. Update GitHub Actions and
pin all action references to specific vx.y.z SHAs.
Then audit the resulting GitHub configuration
for security findings.
Informational/ignored and some suppressed are fine.

```shell
uvx gha-tools@latest autoupdate --pin=all -s specific --write .github/workflows
uvx zizmor@latest .github/
```

Always last. Get situated for release.
If Mac/linux, use `bash sit.sh`.

```shell
./sit.ps1
uvx cffconvert --validate
uvx --with packaging validate-pyproject pyproject.toml
uvx pup-check@latest
```

Preview documentation site. Click the provided web address <http://localhost:8000>.
Hit CTRL+c to quit.

```shell
uv run python -m zensical serve
```

Verify build.

<!-- markdownlint-disable MD013 -->

```shell
uv run python -c "import shutil; from pathlib import Path; shutil.rmtree(Path('dist'), ignore_errors=True)"

uv build
uvx twine check dist/*
```

<!-- markdownlint-enable MD013 -->

### Task 3. Commit, push, tag

```shell
git add -A
git commit -m "Prepare X.Y.Z"
git push -u origin main
```

Verify actions run on GitHub. After success:

```shell
git tag vX.Y.Z -m "X.Y.Z"
git push origin vX.Y.Z
```

### Task 4. Verify Publication

Verify that the GitHub Release and PyPI publication succeeded.

## Release Recovery (Only As Needed)

If PyPi publication workflow fails,
check the workflow logs and service status:

- <https://www.githubstatus.com/>
- <https://status.python.org/>
- <https://status.sigstore.dev/>

Check whether the GitHub Release and PyPI distributions already exist
before retrying.

Re-run failed jobs from the GitHub Actions tab.
If the rerun option is unavailable, use the GitHub CLI.
Select the appropriate failed release run when prompted.

```shell
gh run list --workflow release-pypi.yml --limit 5
gh run rerun --failed
```

Preserve existing version tags when retrying publication.

## Delete an Incorrect Tag (Only As Needed)

Use only to correct an erroneous tag, not to retry a failed workflow.
Do not reuse versions already published to PyPI or archived by Zenodo.

```shell
git tag -d vX.Z.Y
git push origin :refs/tags/vX.Z.Y
```

## Links

[Unreleased]: https://github.com/pup-pack/pup-down/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/pup-pack/pup-down/releases/tag/v0.2.0
[0.1.0]: https://github.com/pup-pack/pup-down/releases/tag/v0.1.0

<!-- markdownlint-enable MD024 -->
