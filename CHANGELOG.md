# Changelog

All notable changes to `laranail/installer-headless` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-15

### Changed -- `laravel/framework` floor raised to 13.46

- `laravel/framework` now requires `^13.46`. Releases from 13.0.0 to 13.45.x are named by security
  advisories published on 2026-11-17, 2026-11-24, 2026-12-02 and 2026-12-09, and Composer's security
  blocking refuses them, so no installation could resolve to them anyway; the constraint now says so.

### Changed

- Test credentials are generated at run time with `TestCredentials` instead of being written into
  the tests, and `tests/Architecture/NoLiteralCredentialsTest.php` fails the suite on any literal
  credential left behind, so secret scanning has nothing to report. A second test there keeps
  every generated credential's purpose a single plain word, because secret scanning reads a
  compound purpose as the password itself. The `laranail/package-tools` floor is now `^0.1.10`,
  the first release shipping that check.

- **`docs/tools/security.md` signs links with the vendor-scoped route name.** The expiring-link
  example used `installer-web.index`, which `laranail/installer-web` now serves only as a
  deprecated alias; it now uses `laranail-installer-web.index` and notes the old name still
  resolves with a deprecation notice.
- `require` now declares every Illuminate component `src/` uses: `illuminate/config`,
  `illuminate/container`, `illuminate/encryption`, `illuminate/events`, `illuminate/hashing`,
  `illuminate/log`, `illuminate/notifications`, `illuminate/pipeline` and
  `illuminate/translation`, plus `laravel/framework ^13.0`, because the global helpers `src/`
  calls (`config()`, `app()`, `trans()`, `base_path()`, ...) are defined only in
  `Illuminate/Foundation/helpers.php`. They arrived only transitively before (some through
  `laranail/package-tools`, the rest only through Testbench), so a consumer on a slimmer stack
  could install without one. `tests/Unit/DeclaredRequirementsTest.php` scans `src/` and fails on
  any use the manifest does not declare.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.

## [0.1.0] - 2026-07-11

### Fixed

- **`RoleManager` validated a configured driver class *after* constructing it.** `createDriver()`
  accepts a class name as a driver — a deliberate seam, since `installer.user.role_driver` may name
  a custom `RoleDriver` FQCN — but it called `$container->make($driver)` first and checked
  `instanceof RoleDriver` second. A name that was not a `RoleDriver` therefore had its constructor
  run, along with any container binding it triggered, before being rejected.

  It now checks `is_a($driver, RoleDriver::class, true)`, which answers from the class definition
  without building anything. The post-construction check stays, because the container may be bound
  to return something else for that class name. Valid drivers, built-in names and `extend()`
  registrations are unaffected.

  `laranail/captcha`'s adapter factory already named this as its reason for resolving through an
  exhaustive `match` on an enum instead: acceptable for a value a developer writes, wrong for one
  arriving from a config file an operator edits and, in a multi-tenant install, from a database row.

### Added

- `tests/Feature/RoleDriverResolutionTest.php` — asserts a rejected class is never constructed, and
  that the class-name seam still resolves a genuine driver.

Initial public release.

[Unreleased]: https://github.com/laranail/installer-headless/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/laranail/installer-headless/compare/v0.1.0...v0.1.1
