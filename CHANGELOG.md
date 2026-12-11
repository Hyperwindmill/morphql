# Changelog

All notable changes to MorphQL are documented in this file.
All packages share a single version number.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.49] - 2026-12-11

### Fixed
- **php**: inputs larger than 128 KiB no longer fail with `MorphQL CLI error (exit code 127)`. The data is now sent to the CLI on stdin instead of as a command-line argument, on both the `node` and `qjs` runtimes.

## [0.1.48] - 2026-12-10

### Added
- **php**: new `queries` option (name => query text) on `MorphQL::execute()`, the constructor and `run()`, to supply the subqueries used by `morph('name', value)`. Works on both the `node` and `qjs` runtimes.
- **cli**: the QuickJS entry accepts `-s name=file` subqueries, like the Node CLI.
- **cli**: the QuickJS entry now caches compiled queries in `--cache-dir`; repeated calls of the same query no longer recompile it.

### Changed
- **php**: a missing QuickJS binary is downloaded into the package `bin/` folder when it is writable (cache dir otherwise), so a packaged `vendor` folder ships it. The README explains how to install it at `composer install` time.

## [0.1.47] - 2026-11-01

### Fixed
- **cli**, **store**, **playground**: internal `@morphql/*` dependencies now use a matching version range (`^0.1.47`) instead of `*`, so installs no longer resolve stale versions of core/store.

### Security
- Dependencies refreshed and lockfile overrides added to close open Dependabot alerts (dompurify, form-data, multer, lodash-es, js-yaml).
