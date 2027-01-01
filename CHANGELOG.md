# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- README.md describing the website, stack, repository structure, local preview, deployment, brand and third-party services.
- AGENTS.md with contribution, review, production deployment, security and content rules.
- CHANGELOG.md to record notable changes.

### Changed

- Added `AGENTS.md` and `CHANGELOG.md` to the FTP deploy exclude list in `.github/workflows/main.yml` to prevent them from being published to the public web root.

### Fixed

- Rewrote the `exclude` value in `.github/workflows/main.yml` to the bracketed comma-separated format required by `SamKirkland/FTP-Deploy-Action@4.0.0`; the previous multi-line YAML block format was not parsed by the action and excludes were never applied.
