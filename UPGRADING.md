# Upgrade Guide

This document describes breaking changes and how to upgrade. For a complete list
of changes, including minor and patch releases, please refer to the
[changelog](CHANGELOG.md).

## [Unreleased]

### Upstream failure reports

`reusable-upstream-issue.yml` now opens an issue or adds a comment whenever it
runs on `main`. Remove `tests-result` from `with`. List the upstream checks
under `needs` and set `if: failure()` on the calling job so it reports only
failures.

Replace the reporting job's `issues: write` permission with the credentials of a
GitHub App that has write access to issues in the calling repository. For
example, this job reports failures in either of the two Qiskit checks.

```yaml
report-qiskit-failure:
  needs: [qiskit-c-api-check, qiskit-upstream-tests]
  if: failure()
  uses: munich-quantum-toolkit/workflows/.github/workflows/reusable-upstream-issue.yml@<workflows-sha>
  with:
    name: Qiskit
    upstream-repository: Qiskit/qiskit
  secrets:
    APP_ID: ${{ secrets.APP_ID }}
    APP_PRIVATE_KEY: ${{ secrets.APP_PRIVATE_KEY }}
```

## [3.1.0]

### Python type checking

`reusable-python-linter.yml` now runs ty by default. Remove `enable-mypy` from
the workflow call, even if you set it to `false`.

To run type checks, make sure your pre-commit configuration includes the `ty`
hook from [astral-sh/ty-pre-commit]. To skip them, set `enable-ty: false`.

### Change detection

`reusable-change-detection.yml` now takes a single `extend-default-filters`
input in place of the five `additional-*-files` inputs. If you use only the
default filters, you can leave the workflow call unchanged.

Copy each list of patterns to the keys shown below. If two inputs share a key,
combine their patterns into a single list. The workflow rejects duplicate keys
and blank patterns.

| Previous input            | Keys in `extend-default-filters` |
| ------------------------- | -------------------------------- |
| `additional-test-files`   | `cpp-tests`, `python-tests`      |
| `additional-cpp-files`    | `cpp-tests`, `cpp-linter`        |
| `additional-python-files` | `python-tests`, `python-linter`  |
| `additional-cd-files`     | `cd`                             |
| `additional-docs-files`   | `docs`                           |

For example, replace `additional-test-files: '["fixtures/**"]'` with the
following configuration to keep running both test suites when fixtures change.

```yaml
with:
  extend-default-filters: |
    {"cpp-tests": ["fixtures/**"], "python-tests": ["fixtures/**"]}
```

See the [usage guide](docs/usage.md#reusable-change-detectionyml) for more
examples.

### Qiskit upstream checks

Qiskit checks now use the same workflows as other upstream dependencies.

- For tests, replace `reusable-qiskit-upstream-tests.yml` with
  `reusable-upstream-tests.yml` and add `session: qiskit` under `with`.
- For issue reporting, replace `reusable-qiskit-upstream-issue.yml` with
  `reusable-upstream-issue.yml`. Add `name: Qiskit` and
  `upstream-repository: Qiskit/qiskit` under `with`. Keep `tests-result` and the
  `issues: write` permission.

### GitHub releases

`reusable-github-release.yml` no longer attaches C++ archives automatically. To
keep publishing the archives and their `SHA256SUMS` file, add these inputs to
the release job.

```yaml
with:
  asset-artifact-pattern: cpp-archives-*
  generate-checksums: true
```

If you publish releases without attachments, omit both inputs.

The workflow stops if a draft already exists for the requested tag. Review and
remove the draft before rerunning the release job.

If you use a GitHub App, pass both `APP_ID` and `APP_PRIVATE_KEY`. Otherwise,
omit both secrets.

### Optional release automation

Projects that use uv can adopt either workflow independently in `cd.yml`. Both
take `version: ${{ inputs.version }}` and need `contents: read`.

- Replace an inline version check with
  [`reusable-release-validation.yml`](docs/usage.md#reusable-release-validationyml).
  It checks that the requested version matches the project version on `main`.
  Keep the job name `check-release` and use `${{ inputs.version }}` in
  downstream jobs that need the version.
- To open a PR for the next development version, run
  [`reusable-dev-version-bump.yml`](docs/usage.md#reusable-dev-version-bumpyml)
  after the last publishing job. Pass `APP_ID` and `APP_PRIVATE_KEY` for a
  GitHub App with write access to contents and pull requests.

## [3.0.0]

### Python packaging

Replace the job calling `reusable-python-packaging-sdist.yml` and the wheel job
with one packaging job. Choose the workflow that matches your wheel build.

- For uv, replace `reusable-python-packaging-wheel-build.yml` with
  `reusable-python-packaging-build.yml`.
- For cibuildwheel, replace `reusable-python-packaging-wheel-cibuildwheel.yml`
  with `reusable-python-packaging-cibuildwheel.yml`. Remove the caller's wheel
  matrix and `runs-on` input. To customize the runners, pass their labels as a
  JSON array in `runners`.

Update downstream `needs` references and aggregate checks to use the new job.

### GitHub releases

In `cd.yml`, use the reusable release workflow to publish a GitHub release and
create its tag at the commit you built.

1. Start with a manual `workflow_dispatch` and check that the requested version
   matches the package version at the release commit.
2. Build the release artifacts and wait for any required release approval. If
   the build derives its version from Git tags, supply the version at build
   time.
3. Call `reusable-github-release.yml` with `version` (without the `v` prefix)
   and `release-name`. Grant the calling job `contents: write`.
4. If you publish to PyPI, use a separate job in `cd.yml` with trusted
   publishing after the GitHub release.

The release workflow uses `GITHUB_TOKEN` by default. If the new tag or release
should trigger another workflow, such as a documentation build, pass both
`APP_ID` (the GitHub App client ID) and `APP_PRIVATE_KEY` for an app installed
with write access to the repository's contents.

See the full list of options in the
[usage guide](docs/usage.md#reusable-github-releaseyml).

### C++ compiler selection

Remove the `compiler` input from Ubuntu, macOS, and Windows C++ test jobs.

- On Ubuntu, omit `compiler: gcc` to use the runner default, or replace a
  versioned selection such as `compiler: clang-23` with `clang-version: 23`. For
  the runner's unversioned Clang, set `CC` to `clang` and `CXX` to `clang++` in
  the CMake configure preset.
- On macOS, AppleClang is the default. For Homebrew GCC or LLVM, add the formula
  to `brew-packages` and select its executables in the CMake configure preset.
  Set any sysroot or linker flags your build needs in the same preset.
- On Windows, MSVC is the default. To use `clang-cl`, select it in the CMake
  configure preset passed as `preset-name`.

If your branch protection requires individual C++ test checks, update their
names to match the new workflow jobs.

C++ lint now defaults to Clang 23 and C++20. To retain the previous defaults,
set `clang-version: 18` and `cpp-linter-extra-args: "-std=c++17"`. To use the
C++ standard from the compilation database, set `cpp-linter-extra-args: ""`.

### Change detection

Grant `pull-requests: read` to jobs that call `reusable-change-detection.yml`.
Pass `additional-cpp-files`, `additional-python-files` and `additional-cd-files`
as strings containing JSON arrays, for example
`additional-python-files: '["mlir/**"]'`.

Use `additional-docs-files` and `additional-test-files` for documentation or
test inputs outside the default paths. Use `additional-cpp-files` for extra
native source trees, such as `["lib/**"]`. Globs match repository-relative
paths. Use `**/name` to match at any depth. A leading `!` excludes matches even
if another glob includes them.

### Provider credentials

Shared workflows no longer forward IQM or AWS provider credentials. Remove
explicit AWS secret arguments when migrating from
`reusable-python-packaging-wheel-cibuildwheel.yml`. Run authenticated provider
checks in repository-local workflows that configure their own credentials.

### MQT Core updates

Remove jobs that call `reusable-mqt-core-update.yml`. To keep receiving release
updates, use the CMake Renovate preset and annotate the MQT Core release pin in
`cmake/ExternalDependencies.cmake` as described in the
[Templates usage guide](https://github.com/munich-quantum-toolkit/templates/blob/main/docs/usage.md#configure-renovate).

If you used `update-to-head` or maintain a separate `MQT_CORE_VERSION` minimum,
manage those updates separately. Leave development commits unannotated to keep
them pinned.

### Workflow version pins

Existing minor-version tags such as `v2.5` stay on their current commits. To
upgrade a workflow pinned to a minor-version tag, replace the tag in `uses` with
the full commit SHA of the release you want to use.

### C++ checkout history

C++ tests, installation checks, coverage, and linting fetch only the latest
commit by default. Pass `fetch-depth: 0` to jobs whose CMake configuration needs
full Git history and tags, for example for version detection.

### CI concurrency

If your calling workflow groups concurrent runs by `github.head_ref`, replace
`${{ github.head_ref || github.run_id }}` with
`${{ github.event.pull_request.number || github.run_id }}` so PRs from different
forks can run independently.

## [2.5.10]

Windows wheel jobs now build with native MSVC for the runner architecture and
the Ninja generator, which supports CMake compiler launchers. Build Windows
wheels for each architecture on a runner of that architecture; cross-compiling
from one Windows runner is not supported.

## [2.5.3]

The Python linter accepts `use-sccache-gha: false` to disable the GitHub
compiler cache backend and its usage check. Local `sccache` remains installed
for source dependencies, including jobs with `check-stubs: false`. Existing
callers keep remote caching enabled by default.

## [2.5.1]

MLIR-enabled workflows default to LLVM 23.1.2; set `llvm-version` explicitly to
retain an older version. macOS and Windows wheel builds default to
assertion-free SDKs; use `mlir-assertions: true` for older SDKs or builds
needing assertions. Linux wheel projects select their SDK inside cibuildwheel.
Remove the `mlir-debug` input from Windows C++ test jobs.

## [2.5.0]

### Automatic Python stub updates

With `check-stubs: true`, the Python linter can now commit regenerated stubs
automatically. To enable this, forward the organization or repository secrets in
the job calling `reusable-python-linter.yml`:

```yaml
secrets:
  APP_ID: ${{ secrets.APP_ID }}
  APP_PRIVATE_KEY: ${{ secrets.APP_PRIVATE_KEY }}
```

Without these secrets, outdated stubs must still be regenerated and committed
manually.

## [2.4.0]

### Compiler caching

Shared `sccache` is now enabled by default for C++ tests, coverage and linter
builds, and Python tests. These jobs fail if no compilation goes through
`sccache`. For pure Python projects or jobs that do not compile, set
`use-sccache-gha: false` in the calling job.

- C++ coverage and linter builds no longer install `ccache`. Ensure the
  `coverage` and `lint` presets or project configuration select `sccache` via
  `CMAKE_C_COMPILER_LAUNCHER` and `CMAKE_CXX_COMPILER_LAUNCHER`. C++ test
  workflows set these automatically.
- Windows C++ presets must use a generator that supports compiler launchers,
  such as Ninja, or opt out of shared caching. The workflow installs Ninja but
  does not select the generator.
- Python builds must preserve the supplied compiler launcher environment
  variables. Remove explicit or cached CMake settings that override them.

Versions before 2.5.3 have no separate cache opt-out for the Python linter. With
`check-stubs: true`, the `stubs` session must compile through `sccache`. Run
sessions that do not compile outside this workflow with `check-stubs` disabled.

### Targeted C++ lint preparation

With `build-project: true`, `reusable-cpp-linter.yml` accepts `build-target` to
build a single existing CMake target before linting. Leaving it empty preserves
the default build. For targets that only generate files without compiling, also
set `use-sccache-gha: false` to skip cache verification.

### Limiting MQT Core updates

The `reusable-mqt-core-update.yml` workflow now accepts an optional
`max-major-version` input. To keep receiving stable MQT Core 3.x updates after
v4 is released, add the following to the job calling the reusable workflow:

```yaml
with:
  max-major-version: "3"
```

The input is a string containing a nonnegative integer. The workflow selects the
highest stable release version whose major is at most the cap, excluding drafts
and prereleases. It skips updates when no eligible release exists or the
selected release is older than the installed version.

Omit `max-major-version` or leave it empty for unrestricted latest-release
updates. Existing callers do not need to change their configuration. A value of
`"0"` limits updates to the 0.x series.

A supplied cap cannot be combined with `update-to-head: true`; the workflow
rejects that combination before creating a token or checking out the repository.
To update to the latest commit on `main`, omit the cap or leave it empty.

### Opt-in disk cleanup for Python tests

`reusable-python-tests.yml` now defaults `free-disk-space` to `false`. Set it to
`true` if the project needs the previous runner disk cleanup.

## [2.3.0]

The Python test workflow now accepts `sessions` and `draft-sessions` as
JSON-formatted lists of Nox sessions. `sessions` is used for ready pull requests
and non-pull-request events and defaults to `["minimums", "tests"]`.
`draft-sessions` is used for draft pull requests and defaults to
`["tests-3.14"]`.

For example, the following matrix runs the `tests` session for every supported
Python version on ready pull requests and other events, but only the Python 3.14
session on drafts:

```yaml
python-tests:
  name: 🐍 Test
  strategy:
    fail-fast: false
    matrix:
      runs-on:
        [
          ubuntu-24.04,
          ubuntu-24.04-arm,
          macos-26,
          windows-2025,
        ]
  uses: munich-quantum-toolkit/workflows/.github/workflows/reusable-python-tests.yml@v2.3.0
  with:
    runs-on: ${{ matrix.runs-on }}
    sessions: '["tests"]'
    draft-sessions: '["tests-3.14"]'
```

The C++ test workflows for Ubuntu, macOS, and Windows now accept a
`run-on-draft` input. It defaults to `true` for backward compatibility. Set it
to `false` for jobs that should be skipped entirely on draft pull requests, such
as release builds or a Linux x86 build already covered by the coverage job. A
matrix can select this per configuration.

For example, this Linux matrix skips its x86 debug build because it is covered
by the coverage job and its ARM release build because it is not needed on
drafts:

```yaml
cpp-tests-ubuntu:
  name: 🇨 Test 🐧
  strategy:
    fail-fast: false
    matrix:
      include:
        - runs-on: ubuntu-24.04
          compiler: gcc
          preset: debug
          run-on-draft: false
        - runs-on: ubuntu-24.04-arm
          compiler: gcc
          preset: release
          run-on-draft: false
  uses: munich-quantum-toolkit/workflows/.github/workflows/reusable-cpp-tests-ubuntu.yml@v2.3.0
  with:
    runs-on: ${{ matrix.runs-on }}
    compiler: ${{ matrix.compiler }}
    preset-name: ${{ matrix.preset }}
    run-on-draft: ${{ matrix.run-on-draft }}
```

By default, GitHub does not run `pull_request` workflows when a pull request is
marked ready for review. To run the full test workload at that point, add
`ready_for_review` to the pull request activity types in `ci.yml`. Specifying
`types` replaces the defaults, so retain `opened`, `reopened`, and
`synchronize`:

```yaml
on:
  pull_request:
    types: [opened, reopened, synchronize, ready_for_review]
```

## [2.2.2]

This release updates [pypa/cibuildwheel] to `v4.2.0`. As a result, CPython 3.15
wheels are built by default. Consumers may need to skip tests for `cp315-*` in
their `cibuildwheel` configuration if any dependency does not support Python
3.15 yet.

## [2.2.1]

On Windows, `reusable-python-tests.yml` now initializes native MSVC and uses
Ninja so the installed, job-local `sccache` can reuse compiler results between
Python sessions. Compiler results are not stored between jobs or workflow runs.
Linux and macOS setup is unchanged.

To reuse a native build tree between nox sessions, projects may configure a
shared directory in `pyproject.toml`, for example:

```toml
[tool.scikit-build]
build-dir = "build/python/{build_type}"
```

Keep this directory separate from CMake preset build directories.

## [2.2.0]

This release adds a `run-python-linter` output to
`reusable-change-detection.yml`. This output is `true` when changes are made to
`.pre-commit-config.yaml`, among others. This allows
`reusable-python-linter.yml` to run automatically when the `ty` hook is updated.
Consuming repositories must update their CI configuration accordingly.

## [2.1.0]

This release changes how `ty check` is run in `reusable-python-linter.yml`. With
the release of [astral-sh/ty-pre-commit], we now rely on the official pre-commit
hook and no longer support the custom `ty-check` hook. Consuming repositories
must switch to [astral-sh/ty-pre-commit].

## [2.0.3]

### Additional file inputs for change detection

This release adds `additional-cpp-files`, `additional-python-files`, and
`additional-cd-files` inputs to `reusable-change-detection.yml` to extend the
change detection. If provided, the specified files are checked in addition to
the default ones.

### Update to `cibuildwheel` v4

This release updates [pypa/cibuildwheel] to `v4.0.0`. Consumers can simplify
their `cibuildwheel` configuration:

- Remove `cp313t-*` skip selectors. `cibuildwheel` v4 no longer supports CPython
  3.13 free-threaded builds, while CPython 3.14 free-threaded builds remain
  supported.
- Remove overrides that append `uvx abi3audit --strict --report {wheel}` to the
  repair command. `cibuildwheel` v4 audits ABI3 wheels by default.
- Remove explicit `manylinux_2_28` image settings when the project does not need
  a custom image. This is `cibuildwheel` v4's default.
- Remove explicit `delvewheel` installation on Windows. `cibuildwheel` v4
  installs it by default.

Generic free-threaded test skips such as `cp3??t-*` may still be needed when
test dependencies do not provide free-threaded wheels.

## [2.0.2]

### Inheriting project-specific secrets in reusable workflows

Most reusable build, test, lint, and packaging workflows now expose a fixed
whitelist of inherited secrets as environment variables. This is intended for
projects that need to make project-specific credentials available to their CI
steps without requiring workflow-specific configuration for every consuming
repository.

To use this feature, the calling workflow needs to pass `secrets: inherit` to
the reusable workflow invocation. In addition, the calling repository or
environment needs to define the corresponding secrets under the exact same
names.

The supported names are:

- `IQM_TOKEN`
- `IQM_QC_ALIAS`
- `AWS_S3_BUCKET`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

If a project needs one of these values, define the matching repository or
environment secret and inherit secrets in the calling workflow. For example:

```yaml
python-tests:
  uses: munich-quantum-toolkit/workflows/.github/workflows/reusable-python-tests.yml@v2.0.2
  with:
    runs-on: ubuntu-24.04
  secrets: inherit
```

Once inherited, the reusable workflow exposes the secret values as environment
variables with the same names. If one of the listed secrets is not defined by
the calling repository or environment, the corresponding environment variable is
left empty.

## [2.0.0]

This release adapts all C++ workflows to require [CMake presets], providing a
standardized and reproducible way to configure builds across different platforms
while eliminating scattered configuration with string-based arguments.

The testing workflows for macOS, Ubuntu, and Windows
(`reusable-cpp-tests-macos.yml`, `reusable-cpp-tests-ubuntu.yml`, and
`reusable-cpp-tests-windows.yml`) now require a `preset-name` input and no
longer accept `cmake-args` or `config` inputs. On Windows, the new `mlir-debug`
flag can be used for debug MLIR builds.

The coverage and linter workflows (`reusable-cpp-coverage.yml` and
`reusable-cpp-linter.yml`) require `coverage` and `lint` presets, respectively,
and no longer accept `cmake-args`.

An exemplary `CMakePresets.json` can be found below.

```json
{
  "version": 3,
  "configurePresets": [
    {
      "name": "base",
      "hidden": true,
      "binaryDir": "${sourceDir}/build/${presetName}"
    },
    {
      "name": "base-unix",
      "hidden": true,
      "inherits": "base",
      "condition": {
        "type": "inList",
        "string": "${hostSystemName}",
        "list": ["Linux", "Darwin"]
      },
      "description": "Default configuration for Linux and macOS builds. Uses the Ninja generator",
      "generator": "Ninja"
    },
    {
      "name": "base-windows",
      "hidden": true,
      "inherits": "base",
      "condition": {
        "type": "equals",
        "lhs": "${hostSystemName}",
        "rhs": "Windows"
      },
      "description": "Default configuration for Windows builds. Uses the default generator"
    },
    {
      "name": "debug",
      "inherits": "base-unix",
      "displayName": "Debug config",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug"
      }
    },
    {
      "name": "release",
      "inherits": "base-unix",
      "displayName": "Release config",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release"
      }
    },
    {
      "name": "coverage",
      "inherits": "base-unix",
      "displayName": "Coverage config",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "ENABLE_COVERAGE": "ON"
      }
    },
    {
      "name": "lint",
      "inherits": "base-unix",
      "displayName": "Lint config",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "BUILD_MQT_QMAP_BINDINGS": "ON"
      }
    },
    {
      "name": "debug-windows",
      "inherits": "base-windows",
      "displayName": "Windows Debug config",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug"
      }
    },
    {
      "name": "release-windows",
      "inherits": "base-windows",
      "displayName": "Windows Release config",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release"
      }
    }
  ],
  "buildPresets": [
    {
      "name": "debug",
      "configurePreset": "debug"
    },
    {
      "name": "release",
      "configurePreset": "release"
    },
    {
      "name": "coverage",
      "configurePreset": "coverage"
    },
    {
      "name": "lint",
      "configurePreset": "lint"
    },
    {
      "name": "debug-windows",
      "configurePreset": "debug-windows",
      "configuration": "Debug"
    },
    {
      "name": "release-windows",
      "configurePreset": "release-windows",
      "configuration": "Release"
    }
  ],
  "testPresets": [
    {
      "name": "base",
      "hidden": true,
      "output": { "outputOnFailure": true },
      "execution": {
        "repeat": { "mode": "until-pass", "count": 3 },
        "timeout": 600
      }
    },
    {
      "name": "debug",
      "inherits": "base",
      "configurePreset": "debug"
    },
    {
      "name": "release",
      "inherits": "base",
      "configurePreset": "release"
    },
    {
      "name": "coverage",
      "inherits": "base",
      "configurePreset": "coverage"
    },
    {
      "name": "debug-windows",
      "inherits": "base",
      "configurePreset": "debug-windows",
      "configuration": "Debug"
    },
    {
      "name": "release-windows",
      "inherits": "base",
      "configurePreset": "release-windows",
      "configuration": "Release"
    }
  ]
}
```

## [1.18.1]

To reduce complications when uploading artifacts during deployment to PyPI, we
are reverting changes made in [1.17.15]. The `pattern` passed to
[actions/upload-artifact] can be `cibw-` again.

## [1.18.0]

### Rely on MQT App secrets from `mqt-app` GitHub environment

In accordance with the latest guidelines from the [zizmor] linter, the
`reusable-mqt-core-update.yml` workflow now relies on the MQT App secrets from a
dedicated `mqt-app` GitHub environment. This means that the `APP_ID` and
`APP_PRIVATE_KEY` secrets are no longer read from organization-wide secrets.
Instead, they must now be configured in a dedicated `mqt-app` GitHub
environment, which needs to be created in each repository that uses the
`reusable-mqt-core-update.yml` workflow.

## [1.17.15]

Thanks to a change in [actions/upload-artifact], it is now possible to not
archive artifacts before uploading them. We make use of this in
`reusable-python-packaging-sdist.yml` and
`reusable-python-packaging-wheel-build.yml`. As a result, the `pattern` passed
to [actions/upload-artifact] has to be adjusted. For example, `cibw-` needs to
be replaced with `mqt_bench-`.

## [1.17.11]

### Removal of `run-mlir` output from change-detection

This release removes the `run-mlir` output from the change-detection step of the
`reusable-cpp-linter.yml` workflow. The output was only used in MQT Core, where
MLIR will be enabled by default with the next release. Hence, this update
includes `mlir/**` in the regular C++ file filter instead. Since this is only
affecting the MQT Core repository, this is only flagged as a patch release.

### Addition of debug builds for LLVM on Windows

With this release, the C++ testing workflows on Windows will now download a
debug build of LLVM instead of the release build. This is made possible by the
latest release of the [portable-mlir-toolchain] (`2026.01.07`) and the
[setup-mlir] action (`v1.1.0`). This enables debug builds of libraries depending
on the LLVM distributions, such as MQT Core, in debug mode on Windows without
running into ABI issues.

## [1.17.6]

### Checking Python stub files

The optional Python linter workflow for checking Python stub files has been
redesigned to rely on the presence of a nox session called `stubs`, that shall
generate the stub files. An example of such a session would be:

```python
import nox
import shutil
from pathlib import Path

@nox.session(reuse_venv=True, venv_backend="uv")
def stubs(session: nox.Session) -> None:
    """Generate type stubs for Python bindings using nanobind."""
    env = {"UV_PROJECT_ENVIRONMENT": session.virtualenv.location}
    session.run(
        "uv",
        "sync",
        "--no-dev",
        "--group",
        "build",
        env=env,
    )

    package_root = Path(__file__).parent / "python" / "mqt" / "core"
    pattern_file = Path(__file__).parent / "bindings" / "core_patterns.txt"

    session.run(
        "python",
        "-m",
        "nanobind.stubgen",
        "--recursive",
        "--include-private",
        "--output-dir",
        str(package_root),
        "--pattern-file",
        str(pattern_file),
        "--module",
        "mqt.core.ir",
        "--module",
        "mqt.core.dd",
        "--module",
        "mqt.core.fomac",
        "--module",
        "mqt.core.na",
    )

    pyi_files = list(package_root.glob("**/*.pyi"))

    if shutil.which("prek") is None:
        session.install("prek")

    # Allow both 0 (no issues) and 1 as success codes for fixing up stubs.
    success_codes = [0, 1]
    session.run("prek", "run", "license-tools", "--files", *pyi_files, external=True, success_codes=success_codes)
    session.run("prek", "run", "ruff-check", "--files", *pyi_files, external=True, success_codes=success_codes)
    session.run("prek", "run", "ruff-format", "--files", *pyi_files, external=True, success_codes=success_codes)

    # Finally, run ruff-check again to ensure everything is clean.
    session.run("prek", "run", "ruff-check", "--files", *pyi_files, external=True)
```

## [1.17.5]

### MLIR support

This release adds support for setting up MLIR in the C++ and Python workflows
based on the newly created
[`setup-mlir` action](https://github.com/munich-quantum-software/setup-mlir). To
enable MLIR support, you can set the `setup-mlir` option to `true` in the
workflow configuration of all relevant workflows. A specific version of MLIR can
be specified by setting the `llvm-version` option, which needs to be a valid
LLVM version string (e.g., `21.1.8`) that is available via the GitHub action.
For example, the following configuration enables MLIR support with LLVM version
21.1.8 in the C++ linter workflow:

```yaml
uses: munich-quantum-toolkit/workflows/.github/workflows/reusable-cpp-linter.yml@v1.17.5
with:
  setup-mlir: true
  llvm-version: 21.1.8
```

## [1.17.3]

### Type checking with `ty`

This release fixes the `ty` linter workflow, which would always use the latest
version of `ty` available on PyPI. As `ty` is still moving pretty fast and the
latest version may not be stable yet, this was not ideal. This release changes
the behavior to use the version of `ty` listed as a development dependency in
`pyproject.toml`. If you have the `enable-ty` option set to `true` in your
workflow configuration, you **must** add `ty` to your development dependencies
or the workflow will fail.

### Additional customization for the C++ linter

This release adds the optional `cpp-linter-ignore-extra` input to the
`reusable-cpp-linter.yml` workflow. This allows ignoring additional files in the
C++ linter workflow by passing a pipe-separated list of globs. For example, to
ignore all files in the `plugin` directory and the `subdir/third_party`
directory, you can use the following configuration:

```yaml
uses: munich-quantum-toolkit/workflows/.github/workflows/reusable-cpp-linter.yml@v1.17.3
with:
  cpp-linter-ignore-extra: "plugin/**|subdir/third_party/**"
```

## [1.17.0]

This release removes all CodeQL workflows because CodeQL is now run
automatically by GitHub.

## [1.16.0]

This release updates `cibuildwheel` to `v3.1`. As a result, CPython 3.14 wheels
are built by default. As free-threading is no longer experimental, also
free-threaded wheels are built. When upgrading, ensure that the following
conditions are met:

1. `pybind11` modules are marked with `py::mod_gil_not_used()`
2. `cibuildwheel` skips tests for `cp3*t-*` (because Qiskit does not support
   free threading)
3. `cibuildwheel` skips tests for `cp314-*` (because not all dependencies
   support Python 3.14 yet)

## [1.15.0]

The `reusable-qiskit-upstream.yml` workflow has been renamed to
`reusable-qiskit-upstream-tests.yml` to align with the added
`reusable-qiskit-upstream-issue.yml` workflow. The added workflow can be used to
create an issue if the Qiskit upstream tests have failed.

## [1.14.0]

This release overwrites some of the changes released with [1.13.0].

The `reusable-cpp-ci.yml` workflow has been removed. Instead, the
`reusable-cpp-tests-ubuntu.yml`, `reusable-cpp-tests-macos.yml`, and
`reusable-cpp-tests-windows.yml` workflows should be used directly. A matrix
strategy can be defined in the workflow calling the respective test workflows.

Similarly, `reusable-python-ci.yml` workflow has been removed. The
`reusable-python-tests.yml` and `reusable-python-coverage.yml` workflows can be
used instead.

Finally, the `reusable-python-packaging.yml` workflow has been split into
`reusable-python-packaging-sdist.yml`,
`reusable-python-packaging-wheel-build.yml`, and
`reusable-python-packaging-wheel-cibuildwheel.yml`.

## [1.13.0]

This release streamlines the runner and compiler configuration in the C++ as
well as Python workflows. Instead of having an ever-growing list of options for
the C++ and Python testing as well as the Python packaging workflows, the
configuration options have been simplified. Most options have been removed and
replaced with single list options out of which the desired configuration can be
selected. Specifically, the `reusable-cpp-ci.yml` workflow now has the following
new options:

- `ubuntu-runners`: A list of Ubuntu runners to use for the C++ testing
  workflow.
- `ubuntu-compilers`: A list of compilers to use for the C++ testing workflow on
  Ubuntu.
- `ubuntu-configs`: A list of configurations to use for the C++ testing workflow
  on Ubuntu.
- `macos-runners`: A list of macOS runners to use for the C++ testing workflow.
- `macos-compilers`: A list of compilers to use for the C++ testing workflow on
  macOS.
- `macos-configs`: A list of configurations to use for the C++ testing workflow
  on macOS.
- `windows-runners`: A list of Windows runners to use for the C++ testing
  workflow.
- `windows-compilers`: A list of compilers to use for the C++ testing workflow
  on Windows.
- `windows-configs`: A list of configurations to use for the C++ testing
  workflow on Windows.

The `reusable-python-ci.yml` and the `reusable-python-packaging.yml` workflows
have also been updated with the following new option:

- `runners`: A list of runners to use for the workflow.

In addition, support for additional compilers has been added to the C++ testing
workflows. Specifically, the following compilers are now also supported:

- `clang-XX`: The Clang compiler with version `XX` (e.g., `clang-20`) on Linux
  and macOS.
- `gcc-XX`: The GCC compiler with version `XX` (e.g., `gcc-15`) on macOS.

When using the `clang-XX` compiler on Linux and macOS, the necessary
dependencies for MLIR are automatically installed. This is a first step towards
integrating MLIR into the MQT workflows.

## [1.12.0]

This release adds support for running Astral's `ty` type checker as part of the
`reusable-python-linter.yml` workflow. To enable this, you can set the `run-ty`
option to `true` in the workflow configuration. Additionally, the `mypy` type
checker can now be disabled by setting the `run-mypy` option to `false`. While
`ty` is a drop-in replacement for `mypy`, it is still in alpha and may not be as
stable as `mypy`. The current recommendation is to use `ty` and `mypy` in
parallel, as they may catch different issues. Once `ty` is stable, it can be
used as a drop-in replacement for `mypy`. Project may want to add `ty` to their
development dependencies to ensure that the same version is used for all
developers.

```commandline
uv add --dev ty
```

Furthermore, this release changes the `reusable-mqt-core-update.yml` workflow to
use a GitHub App token for creating and editing pull requests. This token has
permissions to trigger workflows in the created pull requests, which is not the
case for the default GitHub token used previously. When using the
`reusable-mqt-core-update.yml` workflow, it is now necessary to pass the
`APP_ID` and `APP_PRIVATE_KEY` as secrets.

```yaml
update-mqt-core:
  name: ⬆️ Update MQT Core
  uses: munich-quantum-toolkit/workflows/.github/workflows/reusable-mqt-core-update.yml@v1.12
  with:
    update-to-head: ${{ github.event.inputs.update-to-head == 'true' }}
  secrets:
    APP_ID: ${{ secrets.APP_ID }}
    APP_PRIVATE_KEY: ${{ secrets.APP_PRIVATE_KEY }}
```

Both variables are stored as organization-wide secrets and do not need to be
explicitly added to each repository.

## [1.11.0]

This release adapts the file filter for the change detection to the new project
structure regarding the Python bindings. This new project structure moves all
Python code (except tests) to the top-level `python` directory and the C++ code
for the Python bindings to the top-level `bindings` directory. Hence, the
directories `src` and `include` then contain only C++ code that is not related
to the Python bindings.

If the old directory structure is still in use, this update may trigger warnings
in C++ files when changes are made only to Python files. Additionally, pure
Python changes will not trigger the Python CI anymore using the old structure.

This release also updates `cibuildwheel` to `v3`, the latest major version
released a couple of weeks ago. Most importantly, the default manylinux images
have been updated to `manylinux_2_28`, so that the following lines are no longer
necessary in Python projects with compiled extensions.

```toml
manylinux-x86_64-image = "manylinux_2_28"
manylinux-aarch64-image = "manylinux_2_28"
manylinux-ppc64le-image = "manylinux_2_28"
manylinux-s390x-image = "manylinux_2_28"
```

In principle, this also marks the point where one could start testing Python
3.14 support, which is currently in beta.

## [1.10.0]

This release adds support for linting Python bindings. To this end, the
`reusable-cpp-linter.yml` workflow adds the option `setup-pybind11` to set up a
Python environment and install the `pybind11` package. By default, this option
is disabled. When enabled, the Python environment is activated automatically
such that CMake will find the `pybind11` package.

This change includes that all `python` subdirectories are not ignored by the
linter anymore. This may result in new warnings when the bindings are changed.
To fix this, enable the option `setup-pybind11` of the `reusable-cpp-linter.yml`
workflow and add the additional workflow argument
`cmake-args: -DBUILD_MQT_[project]_BINDINGS=ON` to the `reusable-cpp-linter.yml`
workflow step where `[project]` is the name of the project you want to build.
This will ensure that the bindings are built and the warnings are resolved.

## [1.9.0]

This release adds support for the new Windows 11 ARM runners. Since not every
tool may be compatible with the new runners, they are opt-in by default. As
such, this release allows explicitly configuring the GitHub runners that will be
used for running the Python packaging workflow. Using the default configuration,
everything will remain the same as before. That is, the workflow will run on:

- Ubuntu 24.04
- Ubuntu 24.04 ARM
- macOS 13
- macOS 14
- Windows 2022

However, to additionally enable the latest Windows 11 ARM runner, you can now
use the following configuration:

```yaml
uses: munich-quantum-toolkit/workflows/.github/workflows/reusable-python-packaging.yml@v1.9
with:
  enable-windows11-arm: true
```

To properly support the new runners, the `msvc-dev-cmd` action has been dropped.
While initial testing has shown minimal impact, this is still a breaking change.
For example, it seems like using Ninja as a generator will lead to the wrong
compiler being used. Consider removing any `-G Ninja` flags from your CMake
invocations under Windows.

<!-- Version links -->

[unreleased]: https://github.com/munich-quantum-toolkit/workflows/compare/v3.1.0...HEAD
[3.1.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.5.10...v3.0.0
[2.5.10]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.5.9...v2.5.10
[2.5.3]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.5.2...v2.5.3
[2.5.1]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.4.2...v2.5.0
[2.4.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.2.3...v2.3.0
[2.2.2]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.0.3...v2.1.0
[2.0.3]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/munich-quantum-toolkit/workflows/compare/v2.0.0...v2.0.2
[2.0.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.18.1...v2.0.0
[1.18.1]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.18.0...v1.18.1
[1.18.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.17.15...v1.18.0
[1.17.15]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.17.11...v1.17.15
[1.17.11]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.17.6...v1.17.11
[1.17.6]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.17.5...v1.17.6
[1.17.5]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.17.3...v1.17.5
[1.17.3]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.17.0...v1.17.3
[1.17.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.16.0...v1.17.0
[1.16.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.15.0...v1.16.0
[1.15.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.14.0...v1.15.0
[1.14.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.13.0...v1.14.0
[1.13.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.12.0...v1.13.0
[1.12.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/munich-quantum-toolkit/workflows/compare/v1.8.1...v1.9.0

<!-- General links -->

[actions/upload-artifact]: https://github.com/actions/upload-artifact
[portable-mlir-toolchain]: https://github.com/munich-quantum-software/portable-mlir-toolchain
[setup-mlir]: https://github.com/munich-quantum-software/setup-mlir
[zizmor]: https://docs.zizmor.sh/
[CMake presets]: https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html
[astral-sh/ty-pre-commit]: https://github.com/astral-sh/ty-pre-commit
[pypa/cibuildwheel]: https://github.com/pypa/cibuildwheel
