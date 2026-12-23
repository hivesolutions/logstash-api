# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

*

### Changed

* Python release candidate removed from the continuous integration pipeline
* Latest version of the checkout action in the CI workflows
* Python 3.15 in the continuous integration pipeline
* Releases built on Python 3.15
* Titles in the steps of the CI workflows
* Line endings of the files normalized to LF

### Fixed

*

## [0.4.0] - 2026-04-08

### Added

* Named logger support via `_log_name` class attribute for scoped logging instead of root logger
* Logging example script in `src/examples/log.py`
* VS Code launch configuration for running the log example

### Changed

* Use lazy log formatting (comma-separated args) instead of eager `%` formatting in warning calls

## [0.3.2] - 2026-04-08

### Changed

* Allowed retry of connection in HTTP calls

## [0.3.1] - 2026-04-02

### Changed

* Disable retry and connection reuse in `log` and `log_bulk` HTTP POST calls

## [0.3.0] - 2026-04-02

### Added

* `VERSION` constant in `base.py` for API client version tracking, exported from `__init__.py`

### Changed

* Updated release instructions in `AGENTS.md` to include `VERSION` value update

### Fixed

* Race condition in `log_buffer` where concurrent threads could both trigger a flush operation

## [0.2.5] - 2026-04-01

### Fixed

* Thread safety issue in `_flush_buffer` that could cause duplicate messages under concurrent access

## [0.2.4] - 2026-04-01

### Changed

* Use appier's built-in logger (`self.logger`) instead of module-level `logging` in `log_bulk` and `_flush_buffer`
* Removed unused module-level `logger` variable and `logging` import from `base.py`

## [0.2.3] - 2026-04-01

### Fixed

* Using pytest on CI deploy job

## [0.2.2] - 2026-04-01

### Fixed

* Issue with deploy CI

## [0.2.1] - 2026-04-01

### Changed

* New build process added to GitHub Actions for automated testing and deployment

## [0.2.0] - 2026-04-01

### Added

* Warning-level logging for failed `log_bulk` and `_flush_buffer` operations with message count and error details

## [0.1.1] - 2024-04-23

### Changed

* Code structure to be compliant with `black`
* Added `raise_e` param in the bulk dump of data
