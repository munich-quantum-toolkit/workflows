<!-- Entries in each category are sorted by merge time, with the latest PRs appearing first. -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on a mixture of [Keep a Changelog] and [Common Changelog].
This project adheres to [Semantic Versioning], with the exception that minor
releases may include breaking changes.

## [Unreleased]

### Changed

- 👷 Switch upstream failure reporting from `GITHUB_TOKEN` to the MQT App
  ([#595]) ([**@denialhaag**])

### Removed

- 🔥 Remove the `tests-result` input from `reusable-upstream-issue.yml` ([#595])
  ([**@denialhaag**])

## [3.1.2] - 2026-12-24

### Changed

- ⬆️ Update [cpp-linter/cpp-linter-action] to `v3.0.2` to prevent C++ lint jobs
  from failing when an idle GitHub connection times out ([#590])

## [3.1.1] - 2026-12-21

### Fixed

- 🐛 Keep the MSVC linker first on `PATH` when Nox builds dependencies for
  Python on Windows ([#588]) ([**@denialhaag**])

## [3.1.0] - 2026-12-21

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#310)._

### Added

- ✨ Allow callers to define path filters for repository-specific CI jobs
  ([#572], [#583]) ([**@denialhaag**])
- ✨ Add a reusable workflow that opens a development version bump PR after
  release ([#560], [#582]) ([**@denialhaag**])
- ✨ Add a reusable workflow to validate the release branch and requested
  project version ([#559]) ([**@denialhaag**])

### Changed

- 🚀 Make `reusable-github-release.yml` fail if a draft release already exists
  for the requested tag ([#581]) ([**@denialhaag**])
- 🚀 Let callers choose which artifacts to attach to GitHub releases and whether
  to generate checksums ([#571], [#581]) ([**@denialhaag**])
- 📦 Fail artifact uploads when no files match `coverage-*.xml` in Python tests
  or `wheelhouse/*.whl` in cibuildwheel jobs ([#584]) ([**@denialhaag**])
- ⬆️ Update [cpp-linter/cpp-linter-action] to `v3.0.0` ([#580])
  ([**@denialhaag**])
- ♻️ Replace the five `additional-*-files` change detection inputs with
  `extend-default-filters` ([#572]) ([**@denialhaag**])
- 🔧 Include `.github/cpp-packaging.json` and `test/install.cmake` in the
  default CD filter ([#572]) ([**@denialhaag**])
- ♻️ Replace the Qiskit upstream test workflow with a reusable workflow that
  runs a caller-selected Nox session ([#573]) ([**@denialhaag**])
- 🔧 Use MSVC and Ninja for upstream tests on Windows ([#567])
  ([**@burgholzer**])
- ⬆️ Update [pypa/cibuildwheel] to `v4.4.0` so macOS and Windows wheel builds
  can use dependencies installed by `before-build` with the uv frontend ([#566])
  ([**@burgholzer**])
- 🔧 Switch Python type checking from Mypy to ty ([#557]) ([**@denialhaag**])

### Removed

- 🔥 Remove `reusable-qiskit-upstream-issue.yml` in favor of
  `reusable-upstream-issue.yml` ([#586]) ([**@denialhaag**])

### Fixed

- 🐛 Pass each Nox session name as a single argument, even when it contains
  spaces ([#584]) ([**@denialhaag**])
- 🐛 Align C++ linting and change detection for CUDA, included sources and
  alternate C++ file extensions ([#583]) ([**@denialhaag**])
- 🐛 Write shared compiler and uv caches on the calling repository's default
  branch, including branches other than `main` ([#585]) ([**@denialhaag**])

## [3.0.0] - 2026-11-27

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#300)._

### Added

- ✨ Add reusable GitHub releases with changelog links, contributor notes,
  optional archive uploads with checksums, and GitHub App authentication
  ([#531], [#537], [#548]) ([**@denialhaag**])
- ✨ Add reusable C++ packaging that builds and tests relocatable archives from
  wheels, including header-only packages ([#520], [#543]) ([**@denialhaag**])
- ✨ Add reusable C++ installation tests ([#516]) ([**@denialhaag**])
- 📚 Build executable documentation in GitHub Actions and publish the HTML and
  offline ZIP to Read the Docs ([#522], [#532]) ([**@burgholzer**])

### Changed

- ⬆️ Update [munich-quantum-software/setup-mlir] to `v1.6.0`, which can reuse
  installed LLVM SDKs ([#550])
- ⬆️ Default C++ lint to Clang 23 and C++20 ([#541]) ([**@denialhaag**])
- ♻️ Build the source distribution and wheels in one reusable workflow call,
  with separate workflows for uv and cibuildwheel ([#544]) ([**@denialhaag**])
- ⚡ Default C++ checks to shallow checkouts with configurable history depth
  ([#535]) ([**@denialhaag**])
- ⚡ Reuse compiler outputs within macOS and Windows wheel jobs when the GitHub
  cache is read-only or cold ([#533]) ([**@burgholzer**])
- ⚡ Select CI checks from one PR file list, including docs builds, Python lint
  for binding changes, and Python tests for fixture changes ([#522], [#538])
  ([**@burgholzer**], [**@denialhaag**])

### Fixed

- 🐛 Keep CI runs for PRs from different forks independent when their branches
  share a name ([#539]) ([**@denialhaag**])
- 🐛 Open or update one GitHub issue per upstream dependency, such as Qiskit,
  when compatibility tests fail on `main` ([#539]) ([**@denialhaag**])
- 🐛 Archive Python coverage reports to support multiple files per runner
  ([#525]) ([**@simon1hofmann**])
- 🐛 Select wheel build tools correctly on Linux runners with custom labels
  ([#526]) ([**@burgholzer**])

### Removed

- 🔥 Remove the `compiler` input from C++ test workflows on Ubuntu, macOS, and
  Windows ([#542], [#541]) ([**@denialhaag**])
- 🔥 Remove the workflow for updating `vX.Y` release tags ([#545])
  ([**@denialhaag**])
- 🔥 Remove IQM and AWS provider-secret forwarding from shared workflows
  ([#534]) ([**@denialhaag**])
- 🔥 Remove the MQT Core update workflow in favor of the CMake Renovate preset
  from MQT Templates ([#530]) ([**@denialhaag**])

## [2.5.10] - 2026-11-14

### Added

- ✨ Add `use-sccache-gha` to wheel jobs to cache macOS and Windows compilations
  in GitHub Actions and verify that they go through `sccache` ([#464])
  ([**@burgholzer**])

### Changed

- ⚡ Build Windows wheels with native MSVC and Ninja so that CMake compiler
  launchers such as `sccache` take effect ([#464]) ([**@burgholzer**])
- ⚡ Keep Windows wheel environments on the uv cache drive so that uv can
  hard-link packages ([#464]) ([**@burgholzer**])
- ⚡ Save the uv cache only from Python tests and without editable project
  builds ([#464]) ([**@burgholzer**])

## [2.5.9] - 2026-11-05

### Added

- ✨ Allow C++ and Python checks to install additional APT and Homebrew packages
  through workflow inputs ([#509]) ([**@denialhaag**])

## [2.5.8] - 2026-11-04

### Fixed

- 🐛 Report upstream failures with issue-only permissions and when commit
  metadata is unavailable ([#512]) ([**@burgholzer**])

## [2.5.7] - 2026-11-04

### Fixed

- 🐛 File upstream failures under the correct project and find existing issues
  beyond the first page ([#510]) ([**@burgholzer**])

## [2.5.6] - 2026-11-02

### Fixed

- 🐛 Run C++ tests and linting when `CMakePresets.json` changes ([#507])
  ([**@denialhaag**])

## [2.5.5] - 2026-10-23

### Changed

- ⚡ Prune Python dependency caches before saving, retaining wheels built from
  source and keeping cache writes restricted to `main` ([#501])
  ([**@burgholzer**])
- ⬆️ Install the latest upstream `sccache` release for macOS and Windows wheel
  builds and Qiskit upstream tests, matching the other compiler workflows
  ([#501]) ([**@burgholzer**])

### Fixed

- 🐛 Skip remote compiler-cache startup checks so transient storage failures
  fall back to compilation instead of failing the build ([#501])
  ([**@burgholzer**])

## [2.5.4] - 2026-10-23

### Changed

- ⬆️ Update [pypa/cibuildwheel] to `v4.3.4`, including updated manylinux images
  and fixes for the eMudhra CA compromise ([#499])

## [2.5.3] - 2026-10-21

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#253)._

### Fixed

- 🐛 Allow Python lint jobs to disable the GitHub compiler cache with
  `use-sccache-gha: false` while retaining local caching ([#498])
  ([**@burgholzer**])

## [2.5.2] - 2026-10-18

### Changed

- ⬆️ Update [pypa/cibuildwheel] to `v4.3.1` ([#493])

### Fixed

- 🐛 Install `sccache` for Python lint jobs even when stub checks are disabled,
  so native dependencies can build from source during type checking ([#496])
  ([**@burgholzer**])

## [2.5.1] - 2026-10-07

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#251)._

### Changed

- ⬆️ Update [pypa/cibuildwheel] to `v4.3.0` ([#489])
- ⬆️ Default LLVM workflows to LLVM 23.1.2 using
  [munich-quantum-software/setup-mlir] `v1.5.0` ([#486]) ([**@burgholzer**])
- ⚡ Use assertion-free LLVM SDKs by default for macOS and Windows wheel builds,
  with the `mlir-assertions` input to retain assertions. Development workflows
  retain assertions ([#486]) ([**@burgholzer**])

### Removed

- 🔥 Remove the obsolete `mlir-debug` input from Windows C++ tests ([#486])
  ([**@burgholzer**])

## [2.5.0] - 2026-09-25

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#250)._

### Added

- 🐍 Automatically commit outdated Python stubs with the MQT App when
  `check-stubs` is enabled and App credentials are available ([#476])
  ([**@simon1hofmann**])

### Changed

- 👷 Upgrade Ubuntu runners to 26.04 ([#474]) ([**@denialhaag**])

## [2.4.2] - 2026-09-12

### Fixed

- 🐛 Configure `sccache` compiler launchers for C++ coverage and linter builds
  ([#472]) ([**@denialhaag**])

## [2.4.1] - 2026-09-11

### Fixed

- 🐛 Preserve `sccache` statistics during long C++ test and lint jobs by
  disabling its idle timeout ([#470]) ([**@denialhaag**])

## [2.4.0] - 2026-09-11

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#240)._

### Added

- ✨ Allow building a specific CMake target before C++ linting with the optional
  `build-target` input ([#463]) ([**@burgholzer**])
- ✨ Allow limiting MQT Core updates to a maximum supported major version
  ([#461]) ([**@denialhaag**])
- ✨ Make Python test runner disk cleanup opt-in with the `free-disk-space`
  input ([#460]) ([**@burgholzer**])

### Changed

- ⚡ Cache native Python stub builds with `sccache` when `check-stubs` is
  enabled ([#462]) ([**@burgholzer**])
- ⚡ Enable shared `sccache` by default for C++ tests, coverage, and linter
  builds, as well as Python tests, with the `use-sccache-gha` opt-out. Only
  `main` writes to the cache; other refs read from it ([#460])
  ([**@burgholzer**])
- 🔧 Initialize native MSVC and install Ninja for Windows C++ tests so that
  compatible CMake presets can use compiler caching ([#460]) ([**@burgholzer**])

### Fixed

- 🐛 Resolve the selected MQT Core release tag to its commit instead of using
  the first tag returned by GitHub ([#461]) ([**@denialhaag**])

## [2.3.1] - 2026-09-05

### Changed

- ♻️ Directly pass the LLVM installation directory to `cpp-linter` ([#448])
  ([**@simon1hofmann**])

### Fixed

- 🐛 Make pull request zizmor findings fail the workflow directly instead of
  relying on code scanning merge protection ([#457]) ([**@burgholzer**])

## [2.3.0] - 2026-08-24

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#230)._

### Added

- ✨ Allow callers to reduce Python and C++ tests for draft pull requests
  ([#444]) ([**@denialhaag**])

### Fixed

- 🐛 Sign and attribute the commits created by `reusable-mqt-core-update.yml`
  ([#442]) ([**@denialhaag**])
- 🐛 Consider deleted files in `reusable-change-detection.yml` ([#441])
  ([**@denialhaag**])

## [2.2.3] - 2026-08-19

### Added

- 🔐 Allow cross-organization callers to pass AWS and S3 secrets explicitly to
  the reusable `cibuildwheel` workflow ([#432]) ([**@burgholzer**])

### Changed

- ⬆️ Update [munich-quantum-software/setup-mlir] to `v1.4.2` to add support for
  LLVM 21.1.8 with binaries that disable runtime type information (RTTI) for the
  first time ([#434])

### Fixed

- 🐛 Name the Windows coverage report after the platform it was created on
  ([#433]) ([**@denialhaag**])

## [2.2.2] - 2026-08-05

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#222)._

### Changed

- ⬆️ Update [pypa/cibuildwheel] to `v4.2.0` ([#430])
- 📝 Document the `cibuildwheel` v4 configuration cleanup for consumers ([#424])
  ([**@burgholzer**])

## [2.2.1] - 2026-07-29

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#221)._

### Changed

- ⚡️ Initialize native MSVC and use Ninja to activate job-local `sccache` in
  Windows Python test jobs ([#417]) ([**@burgholzer**])

## [2.2.0] - 2026-06-22

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#220)._

### Added

- ✨ Add `run-python-linter` output to `reusable-change-detection.yml` ([#400])
  ([**@denialhaag**])

## [2.1.1] - 2026-06-11

### Changed

- ⬆️ Update [munich-quantum-software/setup-mlir] to `v1.4.1` to ensure
  compatibility with Visual Studio 2022 and 2026 ([#395])

## [2.1.0] - 2026-06-11

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#210)._

### Changed

- 🔧 Run `ty check` through `uvx prek run -a ty` ([#391]) ([**@denialhaag**])
- ⬆️ Update [munich-quantum-software/setup-mlir] to `v1.4.0` to add support for
  more LLVM versions ([#392])

## [2.0.3] - 2026-06-08

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#203)._

### Added

- ✨ Add `additional-cpp-files`, `additional-python-files`, and
  `additional-cd-files` inputs to `reusable-change-detection.yml` ([#390])
  ([**@denialhaag**])

### Changed

- ⬆️ Update `codecov/codecov-action` to `v7.0.0` ([#388]) ([**@denialhaag**])
- ⬆️ Update [pypa/cibuildwheel] to `v4.0.0` ([#389]) ([**@denialhaag**])

## [2.0.2] - 2026-06-01

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#202)._

### Added

- 🔐 Expose the inherited secrets `IQM_TOKEN`, `IQM_QC_ALIAS`, `AWS_S3_BUCKET`,
  `AWS_ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY` as environment variables in
  most reusable build, test, lint, and packaging workflows ([#383])
  ([**@burgholzer**])

### Fixed

🐛 Ensure `reusable-mqt-core-update.yml` runs against `main` ([#380])
([**@denialhaag**])

## [2.0.1] - 2026-05-22

### Fixed

- 🐛 Hardcode build directory in `reusable-cpp-linter.yml` ([#377])
  ([**@denialhaag**])

## [2.0.0] - 2026-05-22

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#200)._

### Changed

- 🚸 Adapt C++ workflows to require [CMake presets] ([#363]) ([**@denialhaag**])
- ♻️ Add `mlir-debug` flag to `reusable-cpp-tests-windows.yml` for requesting a
  debug build of MLIR ([#363]) ([**@denialhaag**])

## [1.18.1] - 2026-04-09

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1181)._

### Changed

- 📦️ Archive packaging-related artifacts again ([#356]) ([**@denialhaag**])

## [1.18.0] - 2026-04-08

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1180)._

### Added

- 🤖 Add zizmor security analysis to CI ([#343]) ([**@burgholzer**])

### Changed

- 🛂 Scope secrets for `reusable-mqt-core-update.yml` to an `mqt-app` GitHub
  environment ([#339]) ([**@burgholzer**])

### Fixed

- 💚 Tweak uv caching so that workflows do not fail on `main` branches due to
  nothing being cached ([#344]) ([**@burgholzer**])

## [1.17.15] - 2026-03-11

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#11715)._

### Changed

- ⬆️ Update [munich-quantum-software/setup-mlir] to `v1.3.0`, which improves
  support for LLVM 22 by re-adding Windows Debug builds ([#335])
  ([**@burgholzer**])
- ⬆️ Update `cibuildwheel` to `v3.4.0` ([#335]) ([**@denialhaag**])
- 📦️ Selectively disable archiving when uploading artifacts ([#332])
  ([**@denialhaag**])

## [1.17.14] - 2026-03-01

### Fixed

- 🐛 Update [munich-quantum-software/setup-mlir] to `v1.2.1` to fix a bug
  preventing the action to run ([#330])

## [1.17.13] - 2026-03-01

### Changed

- ⬆️ Update [munich-quantum-software/setup-mlir] to `v1.2.0`, which adds support
  for LLVM 22 ([#329]) ([**@burgholzer**])

## [1.17.12] - 2026-02-18

### Changed

- 🔧 Run `ty check` through `uvx prek run -a ty-check` ([#323])
  ([**@burgholzer**])

### Removed

- 🔥 Remove the `nick-fields/retry` action on Windows builds, which put an
  artificial 15-minute limit on the build time ([#321]) ([**@burgholzer**])

## [1.17.11] - 2026-01-07

### Added

- ✨ Download Debug builds of LLVM for C++ tests on Windows ([#305])
  ([**@burgholzer**])

### Changed

- 🔧 Include `mlir/**` in C++ change detection ([#300]) ([**@burgholzer**])

### Removed

- 🔥 Remove dedicated `run-mlir` MLIR output for `reusable-change-detection.yml`
  ([#300]) ([**@burgholzer**])

## [1.17.10] - 2026-01-04

### Fixed

- 🐛 Fix `LIT_ARG` handling for Linux and macOS C++ jobs ([#298])
  ([**@burgholzer**])

## [1.17.9] - 2026-01-04

### Fixed

- 🐛 Fix concurrency group overlap in GitHub Actions ([#297])
  ([**@burgholzer**])

## [1.17.8] - 2026-01-04

### Changed

- 🔧 Update CI workflows to use `uv` for installing dependencies and add `lit`
  installation step ([#295]) ([**@burgholzer**])
- 👷 Use new `ubuntu-slim` runners for light workflows ([#292])
  ([**@burgholzer**])

### Fixed

- 🔒 Fix all warnings reported by zizmor ([#296]) ([**@burgholzer**])

## [1.17.7] - 2025-12-23

### Changed

- 🔧 Update [munich-quantum-software/setup-mlir] to `v1.0.0` ([#290])
  ([**@denialhaag**])

## [1.17.6] - 2025-12-21

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1176)._

### Changed

- 🚸 Change to `nox -s stubs` for driving stub generation ([#288])
  ([**@burgholzer**])

## [1.17.5] - 2025-12-19

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1175)._

### Added

- ✨ Add step for checking if Python stub files are up to date ([#286])
  ([**@denialhaag**])
- ✨ Add optional [munich-quantum-software/setup-mlir] input to allow setting up
  MLIR in the C++ and Python workflows ([#270]) ([**@denialhaag**],
  [**@burgholzer**])

### Changed

- 🔧 Do not run Python tests on changes to `.pre-commit-config.yaml` ([#276])
  ([**@burgholzer**])
- 🔧 Do not run C++ tests on changes to bindings ([#276]) ([**@burgholzer**])

## [1.17.4] - 2025-12-05

### Changed

- 🔧 Specify `LDFLAGS` and `SDKROOT` to fix macOS builds with Homebrew Clang
  ([#271]) ([**@denialhaag**])
- 👨‍💻 Simplify the workflow for running `ty` ([#257]) ([**@burgholzer**])

## [1.17.3] - 2025-11-26

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1173)._

### Added

- ✨ Add optional `cpp-linter-ignore-extra` input to allow ignoring additional
  files in C++ linter ([#241]) ([**@flowerthrower**])

### Fixed

- 🐍🚨 Ensure a locked version of `ty` is used when enabled to guarantee
  stability ([#255]) ([**@burgholzer**])

## [1.17.2] - 2025-11-24

### Changed

- 🐍🚨 Use `prek` instead of `pre-commit` for running `mypy` ([#254])
  ([**@burgholzer**])

### Fixed

- 🐍🚨 Ensure project dependencies are installed when running `ty` ([#254])
  ([**@burgholzer**])

## [1.17.1] - 2025-11-20

### Changed

- 👷 Free up disk space before running Python tests ([#247]) ([**@denialhaag**])

## [1.17.0] - 2025-09-10

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1170)._

### Changed

- 📌 Pin GitHub Actions to commit SHAs for increased security (various PRs)

### Removed

- 🔥 Remove CodeQL workflows ([#206]) ([**@denialhaag**])

## [1.16.2] - 2025-08-29

### Changed

- ♻️ Only use workflow-local compiler caching in Python CI and CD ([#188])
  ([**@burgholzer**])

## [1.16.1] - 2025-08-21

### Added

- ✨🐉 Add change detection for MLIR code ([#184]) ([**@burgholzer**])

## [1.16.0] - 2025-07-30

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1160)._

### Changed

- ⬆️ Update `cibuildwheel` to `v3.1.1` ([#157]) ([**@denialhaag**])

## [1.15.1] - 2025-07-29

### Fixed

- 🐛 Fix bug preventing multiple CMake args ([#160]) ([**@denialhaag**])

## [1.15.0] - 2025-07-18

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1150)._

### Added

- 👷 Add `reusable-qiskit-upstream-issue.yml` workflow for creating an issue if
  the Qiskit upstream tests fail ([#151]) ([**@denialhaag**])

### Changed

- ♻️ Rename `reusable-qiskit-upstream.yml` to
  `reusable-qiskit-upstream-tests.yml` ([#151]) ([**@denialhaag**])

## [1.14.0] - 2025-07-17

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1140)._

### Added

- 👷 Add `reusable-python-coverage.yml` workflow for uploading Python coverage
  ([#150]) ([**@denialhaag**])
- 👷 Add `reusable-python-packaging-sdist.yml` workflow for building source
  distributions ([#150]) ([**@denialhaag**])
- 👷 Add `reusable-python-packaging-wheel-build.yml` workflow for building
  wheels using `build` ([#150]) ([**@denialhaag**])
- 👷 Add `reusable-python-packaging-wheel-cibuildwheel.yml` workflow for
  building wheels using `cibuildwheel` ([#150]) ([**@denialhaag**])

### Changed

- ♻️ Move matrix generation to calling workflow ([#150]) ([**@denialhaag**])

### Removed

- 🔥 Remove `reusable-cpp-ci.yml` workflow ([#150]) ([**@denialhaag**])
- 🔥 Remove `reusable-python-ci.yml` workflow ([#150]) ([**@denialhaag**])
- 🔥 Remove `reusable-python-packaging.yml` workflow ([#150])
  ([**@denialhaag**])

## [1.13.0] - 2025-07-16

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1130)._

### Added

- 👷🐧 Allow configuring Clang version in Ubuntu C++ testing workflow ([#146])
  ([**@burgholzer**])
- 👷🍎 Allow configuring GCC and Clang version in macOS C++ testing workflow
  ([#146]) ([**@burgholzer**])
- ✨🐉 Add MLIR configuration when specifying `clang-XX` as the `compiler` in
  the C++ testing workflows on Linux and macOS ([#146]) ([**@burgholzer**])

### Changed

- ♻️ Streamline runner and compiler configuration in C++ as well as Python
  workflows ([#146]) ([**@burgholzer**])

## [1.12.0] - 2025-07-08

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1120)._

### Added

- 🐍🚨 Add support for running Astral's `ty` type checker as part of the
  `reusable-python-linter.yml` workflow ([#128]) ([**@burgholzer**])

### Changed

- 👷 Use GitHub App token for workflow that updates MQT Core ([#142])
  ([**@denialhaag**])
- 🐍🚨 Update `reusable-python-linter.yml` to allow disabling the `mypy` type
  checker ([#128]) ([**@burgholzer**])

## [1.11.0] - 2025-06-15

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1110)._

### Changed

- ⬆️ Update `cibuildwheel` to `v3.0.0` ([#126]) ([**@burgholzer**])
- 💚 Adapt file filter for the change detection to the new project structure
  regarding the Python bindings ([#119]) ([**@ystade**])

## [1.10.0] - 2025-05-23

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1100)._

### Changed

- 🚨 Add support for linting Python bindings with clang-tidy ([#114])
  ([**@ystade**])

## [1.9.0] - 2025-04-26

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#190)._

### Added

- 👷 Add support for Windows 11 ARM runners ([#95], [#96]. [#100])
  ([**@burgholzer**])

### Changed

- 🚸 Allow configuring the runners enabled for Python packaging ([#96])
  ([**@burgholzer**])
- 🔧 Use MSVC generator for Windows builds over Ninja ([#102])
  ([**@burgholzer**])

### Removed

- 🔥 Remove `msvc-dev-cmd` from the Windows runners ([#100]) ([**@burgholzer**])

## [1.8.1] - 2025-04-04

_📚 Refer to the [GitHub Release Notes] for previous changelogs._

<!-- Version links -->

[unreleased]: https://github.com/munich-quantum-toolkit/workflows/compare/v3.1.2...HEAD
[3.1.2]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v3.1.2
[3.1.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v3.1.1
[3.1.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v3.1.0
[3.0.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v3.0.0
[2.5.10]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.10
[2.5.9]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.9
[2.5.8]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.8
[2.5.7]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.7
[2.5.6]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.6
[2.5.5]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.5
[2.5.4]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.4
[2.5.3]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.3
[2.5.2]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.2
[2.5.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.1
[2.5.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.5.0
[2.4.2]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.4.2
[2.4.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.4.1
[2.4.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.4.0
[2.3.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.3.1
[2.3.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.3.0
[2.2.3]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.2.3
[2.2.2]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.2.2
[2.2.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.2.1
[2.2.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.2.0
[2.1.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.1.1
[2.1.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.1.0
[2.0.3]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.0.3
[2.0.2]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.0.2
[2.0.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.0.1
[2.0.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v2.0.0
[1.18.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.18.1
[1.18.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.18.0
[1.17.15]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.15
[1.17.14]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.14
[1.17.13]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.13
[1.17.12]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.12
[1.17.11]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.11
[1.17.10]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.10
[1.17.9]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.9
[1.17.8]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.8
[1.17.7]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.7
[1.17.6]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.6
[1.17.5]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.5
[1.17.4]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.4
[1.17.3]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.3
[1.17.2]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.2
[1.17.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.1
[1.17.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.17.0
[1.16.2]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.16.2
[1.16.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.16.1
[1.16.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.16.0
[1.15.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.15.1
[1.15.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.15.0
[1.14.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.14.0
[1.13.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.13.0
[1.12.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.12.0
[1.11.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.11.0
[1.10.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.10.0
[1.9.0]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.9.0
[1.8.1]: https://github.com/munich-quantum-toolkit/workflows/releases/tag/v1.8.1

<!-- PR links (sorted by PR number in descending order) -->

[#595]: https://github.com/munich-quantum-toolkit/workflows/pull/595
[#590]: https://github.com/munich-quantum-toolkit/workflows/pull/590
[#588]: https://github.com/munich-quantum-toolkit/workflows/pull/588
[#586]: https://github.com/munich-quantum-toolkit/workflows/pull/586
[#585]: https://github.com/munich-quantum-toolkit/workflows/pull/585
[#584]: https://github.com/munich-quantum-toolkit/workflows/pull/584
[#583]: https://github.com/munich-quantum-toolkit/workflows/pull/583
[#582]: https://github.com/munich-quantum-toolkit/workflows/pull/582
[#581]: https://github.com/munich-quantum-toolkit/workflows/pull/581
[#580]: https://github.com/munich-quantum-toolkit/workflows/pull/580
[#573]: https://github.com/munich-quantum-toolkit/workflows/pull/573
[#572]: https://github.com/munich-quantum-toolkit/workflows/pull/572
[#571]: https://github.com/munich-quantum-toolkit/workflows/pull/571
[#567]: https://github.com/munich-quantum-toolkit/workflows/pull/567
[#566]: https://github.com/munich-quantum-toolkit/workflows/pull/566
[#560]: https://github.com/munich-quantum-toolkit/workflows/pull/560
[#559]: https://github.com/munich-quantum-toolkit/workflows/pull/559
[#557]: https://github.com/munich-quantum-toolkit/workflows/pull/557
[#550]: https://github.com/munich-quantum-toolkit/workflows/pull/550
[#548]: https://github.com/munich-quantum-toolkit/workflows/pull/548
[#545]: https://github.com/munich-quantum-toolkit/workflows/pull/545
[#544]: https://github.com/munich-quantum-toolkit/workflows/pull/544
[#543]: https://github.com/munich-quantum-toolkit/workflows/pull/543
[#542]: https://github.com/munich-quantum-toolkit/workflows/pull/542
[#541]: https://github.com/munich-quantum-toolkit/workflows/pull/541
[#539]: https://github.com/munich-quantum-toolkit/workflows/pull/539
[#538]: https://github.com/munich-quantum-toolkit/workflows/pull/538
[#537]: https://github.com/munich-quantum-toolkit/workflows/pull/537
[#535]: https://github.com/munich-quantum-toolkit/workflows/pull/535
[#534]: https://github.com/munich-quantum-toolkit/workflows/pull/534
[#533]: https://github.com/munich-quantum-toolkit/workflows/pull/533
[#532]: https://github.com/munich-quantum-toolkit/workflows/pull/532
[#531]: https://github.com/munich-quantum-toolkit/workflows/pull/531
[#530]: https://github.com/munich-quantum-toolkit/workflows/pull/530
[#526]: https://github.com/munich-quantum-toolkit/workflows/pull/526
[#525]: https://github.com/munich-quantum-toolkit/workflows/pull/525
[#522]: https://github.com/munich-quantum-toolkit/workflows/pull/522
[#520]: https://github.com/munich-quantum-toolkit/workflows/pull/520
[#516]: https://github.com/munich-quantum-toolkit/workflows/pull/516
[#512]: https://github.com/munich-quantum-toolkit/workflows/pull/512
[#510]: https://github.com/munich-quantum-toolkit/workflows/pull/510
[#509]: https://github.com/munich-quantum-toolkit/workflows/pull/509
[#507]: https://github.com/munich-quantum-toolkit/workflows/pull/507
[#501]: https://github.com/munich-quantum-toolkit/workflows/pull/501
[#499]: https://github.com/munich-quantum-toolkit/workflows/pull/499
[#498]: https://github.com/munich-quantum-toolkit/workflows/pull/498
[#496]: https://github.com/munich-quantum-toolkit/workflows/pull/496
[#493]: https://github.com/munich-quantum-toolkit/workflows/pull/493
[#489]: https://github.com/munich-quantum-toolkit/workflows/pull/489
[#486]: https://github.com/munich-quantum-toolkit/workflows/pull/486
[#476]: https://github.com/munich-quantum-toolkit/workflows/pull/476
[#474]: https://github.com/munich-quantum-toolkit/workflows/pull/474
[#472]: https://github.com/munich-quantum-toolkit/workflows/pull/472
[#470]: https://github.com/munich-quantum-toolkit/workflows/pull/470
[#464]: https://github.com/munich-quantum-toolkit/workflows/pull/464
[#463]: https://github.com/munich-quantum-toolkit/workflows/pull/463
[#462]: https://github.com/munich-quantum-toolkit/workflows/pull/462
[#461]: https://github.com/munich-quantum-toolkit/workflows/pull/461
[#460]: https://github.com/munich-quantum-toolkit/workflows/pull/460
[#457]: https://github.com/munich-quantum-toolkit/workflows/pull/457
[#448]: https://github.com/munich-quantum-toolkit/workflows/pull/448
[#444]: https://github.com/munich-quantum-toolkit/workflows/pull/444
[#442]: https://github.com/munich-quantum-toolkit/workflows/pull/442
[#441]: https://github.com/munich-quantum-toolkit/workflows/pull/441
[#434]: https://github.com/munich-quantum-toolkit/workflows/pull/434
[#433]: https://github.com/munich-quantum-toolkit/workflows/pull/433
[#432]: https://github.com/munich-quantum-toolkit/workflows/pull/432
[#430]: https://github.com/munich-quantum-toolkit/workflows/pull/430
[#424]: https://github.com/munich-quantum-toolkit/workflows/pull/424
[#417]: https://github.com/munich-quantum-toolkit/workflows/pull/417
[#400]: https://github.com/munich-quantum-toolkit/workflows/pull/400
[#395]: https://github.com/munich-quantum-toolkit/workflows/pull/395
[#392]: https://github.com/munich-quantum-toolkit/workflows/pull/392
[#391]: https://github.com/munich-quantum-toolkit/workflows/pull/391
[#390]: https://github.com/munich-quantum-toolkit/workflows/pull/390
[#389]: https://github.com/munich-quantum-toolkit/workflows/pull/389
[#388]: https://github.com/munich-quantum-toolkit/workflows/pull/388
[#383]: https://github.com/munich-quantum-toolkit/workflows/pull/383
[#380]: https://github.com/munich-quantum-toolkit/workflows/pull/380
[#377]: https://github.com/munich-quantum-toolkit/workflows/pull/377
[#363]: https://github.com/munich-quantum-toolkit/workflows/pull/363
[#356]: https://github.com/munich-quantum-toolkit/workflows/pull/356
[#344]: https://github.com/munich-quantum-toolkit/workflows/pull/344
[#343]: https://github.com/munich-quantum-toolkit/workflows/pull/343
[#339]: https://github.com/munich-quantum-toolkit/workflows/pull/339
[#335]: https://github.com/munich-quantum-toolkit/workflows/pull/335
[#332]: https://github.com/munich-quantum-toolkit/workflows/pull/332
[#330]: https://github.com/munich-quantum-toolkit/workflows/pull/330
[#329]: https://github.com/munich-quantum-toolkit/workflows/pull/329
[#323]: https://github.com/munich-quantum-toolkit/workflows/pull/323
[#321]: https://github.com/munich-quantum-toolkit/workflows/pull/321
[#305]: https://github.com/munich-quantum-toolkit/workflows/pull/305
[#300]: https://github.com/munich-quantum-toolkit/workflows/pull/300
[#298]: https://github.com/munich-quantum-toolkit/workflows/pull/298
[#297]: https://github.com/munich-quantum-toolkit/workflows/pull/297
[#296]: https://github.com/munich-quantum-toolkit/workflows/pull/296
[#295]: https://github.com/munich-quantum-toolkit/workflows/pull/295
[#292]: https://github.com/munich-quantum-toolkit/workflows/pull/292
[#290]: https://github.com/munich-quantum-toolkit/workflows/pull/290
[#288]: https://github.com/munich-quantum-toolkit/workflows/pull/288
[#286]: https://github.com/munich-quantum-toolkit/workflows/pull/286
[#276]: https://github.com/munich-quantum-toolkit/workflows/pull/276
[#271]: https://github.com/munich-quantum-toolkit/workflows/pull/271
[#270]: https://github.com/munich-quantum-toolkit/workflows/pull/270
[#257]: https://github.com/munich-quantum-toolkit/workflows/pull/257
[#255]: https://github.com/munich-quantum-toolkit/workflows/pull/255
[#254]: https://github.com/munich-quantum-toolkit/workflows/pull/254
[#247]: https://github.com/munich-quantum-toolkit/workflows/pull/247
[#241]: https://github.com/munich-quantum-toolkit/workflows/pull/241
[#206]: https://github.com/munich-quantum-toolkit/workflows/pull/206
[#188]: https://github.com/munich-quantum-toolkit/workflows/pull/188
[#184]: https://github.com/munich-quantum-toolkit/workflows/pull/184
[#160]: https://github.com/munich-quantum-toolkit/workflows/pull/160
[#157]: https://github.com/munich-quantum-toolkit/workflows/pull/157
[#151]: https://github.com/munich-quantum-toolkit/workflows/pull/151
[#150]: https://github.com/munich-quantum-toolkit/workflows/pull/150
[#146]: https://github.com/munich-quantum-toolkit/workflows/pull/146
[#142]: https://github.com/munich-quantum-toolkit/workflows/pull/142
[#128]: https://github.com/munich-quantum-toolkit/workflows/pull/128
[#126]: https://github.com/munich-quantum-toolkit/workflows/pull/126
[#119]: https://github.com/munich-quantum-toolkit/workflows/pull/119
[#114]: https://github.com/munich-quantum-toolkit/workflows/pull/114
[#102]: https://github.com/munich-quantum-toolkit/workflows/pull/102
[#100]: https://github.com/munich-quantum-toolkit/workflows/pull/100
[#96]: https://github.com/munich-quantum-toolkit/workflows/pull/96
[#95]: https://github.com/munich-quantum-toolkit/workflows/pull/95

<!-- Contributor -->

[**@burgholzer**]: https://github.com/burgholzer
[**@ystade**]: https://github.com/ystade
[**@denialhaag**]: https://github.com/denialhaag
[**@flowerthrower**]: https://github.com/flowerthrower
[**@simon1hofmann**]: https://github.com/simon1hofmann

<!-- General links -->

[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
[Common Changelog]: https://common-changelog.org
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
[GitHub Release Notes]: https://github.com/munich-quantum-toolkit/workflows/releases
[cpp-linter/cpp-linter-action]: https://github.com/cpp-linter/cpp-linter-action
[munich-quantum-software/setup-mlir]: https://github.com/munich-quantum-software/setup-mlir
[pypa/cibuildwheel]: https://github.com/pypa/cibuildwheel
[CMake presets]: https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html
