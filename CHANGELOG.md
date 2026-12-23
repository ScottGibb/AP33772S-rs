# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.11](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.10...ap33772s-rs-v0.1.11) - 2026-12-23

### Other

- scope duplicate heading checks to changelog sections

## [0.1.10](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.9...ap33772s-rs-v0.1.10) - 2026-08-24

### Fixed

- *(deps)* bump arbitrary-int in /examples/raspberrypi
- *(deps)* bump arbitrary-int from 2.1.1 to 2.2.0 in /examples/esp32c3
- *(deps)* bump bitbybit from 2.0.0 to 2.0.1 in /examples/raspberrypi
- *(deps)* bump bitbybit from 2.0.0 to 2.0.1 in /examples/esp32c3
- *(deps)* bump defmt from 1.1.0 to 1.1.1 in /examples/esp32c3

### Other

- *(deps)* bump oxsecurity/megalinter from 9 to 10
- Enable auto-merge for minor updates in dependabot.yaml
- *(deps)* bump actions/cache from 5 to 6
- *(deps)* bump actions/checkout from 6 to 7

## [0.1.9](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.8...ap33772s-rs-v0.1.9) - 2026-05-18

### Added

- Make internal command macros crate-private

### Fixed

- *(deps)* bump maybe-async from 0.2.10 to 0.2.11 in /examples/esp32c3
- *(deps)* bump maybe-async in /examples/raspberrypi
- *(deps)* bump defmt from 1.0.1 to 1.1.0 in /examples/esp32c3
- Codeowner scope
- *(deps)* bump esp-bootloader-esp-idf in /examples/esp32c3
- *(deps)* bump embassy-time from 0.5.0 to 0.5.1 in /examples/esp32c3

### Other

- reduce unwanted linters
- *(deps)* bump marocchino/sticky-pull-request-comment from 2 to 3
- *(deps)* bump actions/upload-artifact from 6 to 7

## [0.1.8](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.7...ap33772s-rs-v0.1.8) - 2026-02-16

### Added

- migrate to bitbybit2

### Fixed

- *(deps)* bump bitbybit from 1.4.0 to 2.0.0 in /examples/raspberrypi
- *(deps)* update bitbybit requirement from 1 to 2
- *(deps)* bump arbitrary-int from 2.1.0 to 2.1.1 in /examples/esp32c3
- *(deps)* bump uom from 0.37.0 to 0.38.0 in /examples/raspberrypi

## [0.1.7](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.6...ap33772s-rs-v0.1.7) - 2026-01-05

### Added

- add msrv

## [0.1.6](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.5...ap33772s-rs-v0.1.6) - 2025-12-15

### Added

- *(ci)* Add Dependabot auto merge

### Other

- *(deps)* bump peter-evans/create-pull-request from 7 to 8
- *(deps)* bump actions/upload-artifact from 5 to 6
- *(deps)* bump actions/cache from 4 to 5

## [0.1.5](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.4...ap33772s-rs-v0.1.5) - 2025-12-14

### Other

- fix typos in documentation files
- remove unneeded duplicated line
- Applied MegaLinter Changes

## [0.1.4](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.3...ap33772s-rs-v0.1.4) - 2025-11-25

### Added

- *(versioning)* Update cargo.toml

### Fixed

- *(versioning)* Fixed the cargo lock file issues
- *(deps)* bump arbitrary-int from 1.3.0 to 2.0.0 ([#60](https://github.com/ScottGibb/AP33772S-rs/pull/60))
- *(deps)* bump bitbybit from 1.3.3 to 1.4.0 ([#64](https://github.com/ScottGibb/AP33772S-rs/pull/64))
- *(deps)* bump bitbybit from 1.3.3 to 1.4.0 in /examples/raspberrypi ([#66](https://github.com/ScottGibb/AP33772S-rs/pull/66))

### Other

- Merge branch 'main' into dependabot/github_actions/actions/checkout-6
- *(deps)* bump actions/upload-artifact from 4 to 5 ([#71](https://github.com/ScottGibb/AP33772S-rs/pull/71))
- *(deps)* bump oxsecurity/megalinter from 8 to 9 ([#67](https://github.com/ScottGibb/AP33772S-rs/pull/67))
- *(deps)* bump actions/checkout from 4 to 5 ([#58](https://github.com/ScottGibb/AP33772S-rs/pull/58))

## [0.1.3](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.2...ap33772s-rs-v0.1.3) - 2025-08-21

### Added

- *(workflows)* Add comprehensive GitHub Copilot instructions for AP33772S-rs development ([#51](https://github.com/ScottGibb/AP33772S-rs/pull/51))

### Fixed

- *(imports)* Added missing error type export
- *(imports)* Removed reexport of units
- *(imports)* Fixed embedded_hal_async dep

### Other

- *(docs.rs)* Fixed all docs so that they now are tested with cargo test
- *(docs.rs)* Fixed Synchronous Example
- *(docs.rs)* added active development
- add docs clarification
- Complete API documentation with working examples and tests
- Complete comprehensive documentation for getter and setter methods
- Enhance documentation for lib.rs, types.rs, units.rs, and ap33772s.rs
- *(imports)* Fixed the units import on startup configuration
- Refactored units into its own module
- Apply suggestion from @Copilot
- *(docs.rs)* :sparkles: Added some more documentation
- *(docs.rs)* Added More documentation surrounding exported types
<!-- markdownlint-disable -->
<!-- markdown-link-check-disable -->

## [0.1.2](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.1...ap33772s-rs-v0.1.2) - 2025-08-16

### Fixed

- *(workflows)* Adding PAT Token for Release Plz

### Other

- Release Plz Token Fix ([#45](https://github.com/ScottGibb/AP33772S-rs/pull/45))
- Remove unstable Config Attributes for Docs.rs ([#41](https://github.com/ScottGibb/AP33772S-rs/pull/41))

## [0.1.1](https://github.com/ScottGibb/AP33772S-rs/compare/ap33772s-rs-v0.1.0...ap33772s-rs-v0.1.1) - 2025-08-16

### Other

- missing docs ([#39](https://github.com/ScottGibb/AP33772S-rs/pull/39))

## [0.1.0](https://github.com/ScottGibb/AP33772S-rs/releases/tag/ap33772s-rs-v0.1.0)

<!-- markdownlint-enable -->
<!-- markdown-link-check-enable -->