# Using the MQT workflows

## Reusable workflows

### [`reusable-change-detection.yml`](../.github/workflows/reusable-change-detection.yml)

Use `extend-default-filters` to add globs to `docs`, `cpp-tests`, `cpp-linter`,
`python-tests`, `python-linter` or `cd` while keeping their defaults. Use
`additional-filters` to select repository-specific jobs independently of the
built-in checks.

Both inputs take a JSON object mapping unique filter names to arrays of nonempty
globs relative to the repository root. A file matches a filter when at least one
glob includes it and no glob starting with `!` excludes it.

Use ASCII letters, digits, dots, underscores and hyphens in additional filter
names. Names must be unique ignoring case. Built-in names, `changes`,
`__proto__` and generated `<name>_count` outputs are reserved.

```yaml
change-detection:
  permissions:
    pull-requests: read
  uses: munich-quantum-toolkit/workflows/.github/workflows/reusable-change-detection.yml@<workflows-sha>
  with:
    extend-default-filters: |
      {"python-tests": ["test/fixtures/**"]}
    additional-filters: |
      {
        "schemas": ["schemas/**", "!schemas/README.md"],
        "examples": ["examples/**", "noxfile.py"]
      }
```

The `matched-additional-filters` output is a JSON array containing only the
names of matching additional filters. It is `[]` when no filters are configured
or none match. When path detection is skipped, it contains all configured names.

Use the output in a job that depends on change detection.

```yaml
needs: change-detection
if: contains(fromJSON(needs.change-detection.outputs.matched-additional-filters), 'schemas')
```

### [`reusable-cpp-install-tests.yml`](../.github/workflows/reusable-cpp-install-tests.yml)

Runs `cmake -P test/install.cmake` from the repository root. Provide a script
that:

1. Configures and builds the project using the workflow's compiler and generator
   settings.
2. Installs it to a temporary directory and relocates that installation.
3. Builds and runs a separate consumer using the installed headers and exported
   CMake targets, without relying on the source or build tree.

The checks must run offline and propagate build and test failures as script
errors.

### [`reusable-cpp-packaging.yml`](../.github/workflows/reusable-cpp-packaging.yml)

Packages wheel artifacts as standalone C++ archives, tests them after
relocation, and uploads `cpp-archives-<runner>`.

The wheel artifact must contain one project's wheels for that platform. When
multiple Python variants are available, the first non-musllinux wheel in
lexicographic filename order supplies the C++ installation. That installation
must be independent of the Python variant.

Provide `.github/cpp-packaging.json` in the calling repository:

```json
{
  "package": "my-library",
  "install-prefix": "my/package"
}
```

`package` names the exported CMake package. `install-prefix` is its directory
inside the wheel. Archive names use the wheel's platform tag.

Only the CMake installation directories (`bin`, `include`, `lib`, `lib64`, and
`share`) are included, leaving out Python modules and bindings. Shared libraries
must use relocatable runtime search paths.

The caller's `test/install.cmake` must also accept `-Dinstalled_prefix=<path>`
to test an existing installation without rebuilding the package. Wheels must
include headers, CMake package files, and license notices.

### [`reusable-cpp-tests-macos.yml`](../.github/workflows/reusable-cpp-tests-macos.yml)

Runs C++ tests with AppleClang by default. To use a Homebrew compiler, add its
formula to `brew-packages` and select its executables in the CMake preset.

### [`reusable-cpp-tests-ubuntu.yml`](../.github/workflows/reusable-cpp-tests-ubuntu.yml)

Runs C++ tests with the runner's default compiler unless the CMake preset
selects another. To use a specific Clang release, pass its major version to
`clang-version`.

### [`reusable-cpp-tests-windows.yml`](../.github/workflows/reusable-cpp-tests-windows.yml)

Runs C++ tests in the Visual Studio developer shell, using MSVC by default. To
use `clang-cl` with Ninja, set `CC` and `CXX` to its executable in the CMake
preset.

### [`reusable-dev-version-bump.yml`](../.github/workflows/reusable-dev-version-bump.yml)

Opens a PR for the next patch development version (for example, `1.8.1.dev0`
after `1.8.0`). The workflow skips the bump if the version on `main` no longer
matches the release.

Call the workflow after the final publication job. Pass
`version: ${{ inputs.version }}` and grant `contents: read`. Provide `APP_ID`
and `APP_PRIVATE_KEY` for a GitHub App with write access to contents and pull
requests.

The workflow updates `pyproject.toml` and refreshes `uv.lock` if tracked. For a
versioned CMake project, the root `CMakeLists.txt` must declare the released
version literally in `project(...)` and set `PROJECT_VERSION_PRERELEASE` to
`""`.

If the bump PR is still open, a rerun updates its branch and preserves the
title, description and labels.

### [`reusable-docs.yml`](../.github/workflows/reusable-docs.yml)

Builds documentation with `uvx nox --non-interactive -s docs`. The session must
produce `docs/_build/html/index.html`. Use the change detector's `run-docs`
output to condition the job and include it in the aggregate CI check.

For Read the Docs publication, call the workflow from a default-branch
`workflow_run` listener for completed builds. Provide a Read the Docs token and
project slug. PR previews use the PR number, the default branch publishes as
`latest`, and tags publish under their own names. The highest stable version
also updates `stable`. See the [direct upload guide].

### [`reusable-github-release.yml`](../.github/workflows/reusable-github-release.yml)

Publishes a GitHub release with links to the project's changelog and optional
upgrade guide, or with GitHub's full generated release notes. New-contributor
notes are included when available. Publishing creates the version tag at the
caller's commit and fails if that tag already exists. Pass `previous-version`
(for example, `3.2.0`) to set the starting point for both the release notes and
the comparison link when releasing from a maintenance branch.

To attach release assets, pass `asset-artifact-pattern` to select artifacts
uploaded earlier in the same workflow run. Use unique filenames across the
selected artifacts because release assets share one directory. Set
`generate-checksums: true` to include a `SHA256SUMS` file. The workflow uploads
the assets to the draft before publishing.

Publication uses the calling repository's `GITHUB_TOKEN` by default. To trigger
tag or release workflows, pass a GitHub App's client ID as `APP_ID` and its
private key as `APP_PRIVATE_KEY`. The app needs permission to write repository
contents. Retrying the workflow preserves a published release.

### [`reusable-python-packaging-build.yml`](../.github/workflows/reusable-python-packaging-build.yml)

Builds a source distribution with uv, then builds a pure Python wheel from that
archive. It uploads them as `cibw-sdist` and `cibw-wheel`, with a `dev-` prefix
on pull requests.

### [`reusable-python-packaging-cibuildwheel.yml`](../.github/workflows/reusable-python-packaging-cibuildwheel.yml)

Builds a source distribution alongside platform wheels for Linux, macOS, and
Windows. To choose which runners build wheels, pass their labels as a JSON array
in `runners`. It uploads `cibw-sdist` and `cibw-wheels-<runner>`, with a `dev-`
prefix on pull requests.

### [`reusable-release-validation.yml`](../.github/workflows/reusable-release-validation.yml)

Call this before packaging or release approval. It checks that the dispatch runs
on `main` and that the requested stable `X.Y.Z` matches `uv version --short` at
the dispatched commit. Keep `needs: check-release` on jobs gated by this check
and use `${{ inputs.version }}` wherever the release version is needed.

```yaml
check-release:
  permissions:
    contents: read
  uses: munich-quantum-toolkit/workflows/.github/workflows/reusable-release-validation.yml@<workflows-sha>
  with:
    version: ${{ inputs.version }}
```

### [`reusable-upstream-tests.yml`](../.github/workflows/reusable-upstream-tests.yml)

Set `runs-on` and `session` to run a Nox session against an upstream dependency.
For example, use `session: qiskit` to run the project's Qiskit session.

### [`reusable-upstream-issue.yml`](../.github/workflows/reusable-upstream-issue.yml)

Pass the upstream job's result as `tests-result`, the project's display name as
`name` and its GitHub repository as `upstream-repository`. Grant `issues: write`
and use `if: failure()` so the job can run after a failed dependency. On `main`,
the workflow opens an issue or comments on the existing one when `tests-result`
is `failure`.

[direct upload guide]: https://docs.readthedocs.com/platform/stable/guides/build/direct-upload.html
