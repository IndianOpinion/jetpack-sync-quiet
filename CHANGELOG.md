# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- The CI workflow moves from `.github/workflows-pending/` to
  `.github/workflows/ci.yml`, so the checks CONTRIBUTING describes run on
  every push and pull request (#6).

### Fixed

- Deactivating the plugin now removes its cron events,
  `jetpack_sync_quiet_guard` and `jetpack_sync_quiet_guard_after_upgrade`,
  on every site when network-deactivated. There was no deactivation hook,
  so the daily guard stayed in the cron array and WordPress rescheduled it
  for ever with no callback. Settings stay until uninstall (#11).
- README: the Composer install now works while the Packagist listing is
  pending. It adds the GitHub repository as a `vcs` source with
  `"no-api": true`, so no GitHub token is needed, and gives the steps that
  put the plugin in the site's plugins folder rather than `vendor/`:
  allowing and requiring `composer/installers`, and `installer-paths` when
  `composer.json` is not in the WordPress root. The must-use install with
  Composer now gives the `installer-paths` entry and the loader copy (#5).

## [0.1.0] - 2026-11-11

### Added

- `pre_option` filter that makes Jetpack read `dedicated_sync_enabled` as
  `"0"` without changing the stored value.
- `sync_via_cron` forced on by default, with a constant and a filter to opt out.
- Tunables for `max_queue_size`, `max_queue_lag`, `upload_max_rows`,
  `upload_max_bytes`, `cron_sync_time_limit`, `sync_wait_time`, the
  incremental sync cron interval and the full-sync cron interval, each limited
  to half to four times Jetpack's default.
- Guard: drift events when the stored value changes, a daily check, a check
  after plugin upgrades, and a once-a-day fallback write through Jetpack's
  settings API if the filter stops reaching Jetpack.
- Detection of the Jetpack Sync package by class, so plugins other than
  Jetpack that bundle it are covered.
- Status report: plugin state, install type, Jetpack version, effective and
  stored values, queue size and lag, last successful sync, cron health,
  `DISABLE_WP_CRON` and system cron, time limit against `max_execution_time`,
  tunables with their source, warnings.
- WP-CLI command `wp jetpack-sync-quiet` with `status`, `settings`,
  `guard run` and `purge`.
- Read-only admin page under Tools and under Network Admin, Settings, with a
  "Run guard now" button.
- Must-use loader, `uninstall.php`, examples and a measurement guide.

[Unreleased]: https://github.com/IndianOpinion/jetpack-sync-quiet/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/IndianOpinion/jetpack-sync-quiet/releases/tag/v0.1.0
