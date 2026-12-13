# Changelog

All notable changes to this project are documented in this file.

## 2026-12-13

- Aligned root `.gitignore` with the Flutter `test_version` baseline (`/coverage/`, `.widget_preview/`, and current Flutter/Dart ignore rules).
- Commit: :memo: Aligned .gitignore with Flutter test_version baseline.

- Removed obsolete `build_runner` step from the README coverage section (mocks no longer use code generation).
- Commit: :memo: Updated README coverage instructions after Mocktail migration.

## 2026-12-12

- Aligned with Flutter 3.50 stable / Dart ^3.14.3 (test_version baseline).
- Commit: :arrow_up: Align build toolchain and dependencies with Flutter 3.14 baseline.
  - Upgraded Pub dependencies (including material_ui ^1.13.0).


## 2026-11-22

- Linux CI E2E runs under xvfb-run for headless GitHub Actions runners.
- Migrated SharePlus sharing API (ShareParams) for Flutter analyze.

- Commit: Added web platform, integration tests, and Linux CI E2E.
  - Recreated web host, integration_test, and CI Linux E2E step.

## 2026-11-14

- Commit: Updated Dart SDK to ^3.14.0.
  - Migrated Material imports to material_ui, upgraded dependencies to their latest major versions and adapted the file picker to the new API.

## 2026-11-07

- Commit: Added url_launcher and a GitHub button to the About dialog.
  - Added the url_launcher ^6.3.3 dependency and a GitHub button inside the About dialog that opens https://github.com/william-franco.

## 2026-11-01

- Commit: Updated CI system.
  - Updated the CI workflow configuration to keep automated checks current.
- Commit: Updated Dart SDK to ^3.13.7.
  - Aligned the Dart SDK constraint with the test_version reference and updated the README stack table.

## 2026-10-10

- Commit: Updated Flutter SDK and dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-09-19

- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-09-12

- Commit: Standardized README License section.
  - Improved the project documentation and clarified how the project is used or maintained.
- Commit: Updated project documentation.
  - Improved the project documentation and clarified how the project is used or maintained.

## 2026-09-07

- Commit: Re-enabled flutter analyze in CI, propagated ResultPattern and added clean arch tests.
  - Improved automated build, analysis, testing, or delivery checks for the project.

## 2026-08-30

- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-08-22

- Commit: Use == instead of identical in emitState.
  - Applied the change described by this commit and integrated it into the project history.
- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-08-16

- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.
- Commit: Updated dependencies and native folders.
  - Refreshed dependency versions and related build configuration to keep the project current.
- Commit: Added MVVM flat architecture with Quill rich text editor.
  - Refined the project structure and responsibilities to improve maintainability and extensibility.

## 2026-07-11

- Commit: Initial commit.
  - Established the initial project structure and baseline implementation.
