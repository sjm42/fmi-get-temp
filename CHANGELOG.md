# Changelog

Notable changes to `fmi_get_temp`, newest first. The layout follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Versions up to 1.5.0 were reconstructed from the git log. The repository has no
release tags, so each version is dated by the commit that set it in
`Cargo.toml`, and commits made after a version bump are listed under the next
version. The original commit messages are quoted under each version, except for
the routine `cargo update` commits that only touch `Cargo.lock`.

## [Unreleased]

## [1.5.2] - 2027-01-01

### Changed

- Updated dependencies, including `jiff` 1.2.

## [1.5.1] - 2026-12-31

### Added

- The Apache License 2.0 text, in `LICENSE-APACHE`. `Cargo.toml` already declared
  the project as `MIT OR Apache-2.0`, but only the MIT text was included.

### Changed

- Renamed `LICENSE` to `LICENSE-MIT`.
- The program can be built without git, such as from a source archive. The branch
  and commit are then shown as `unknown` in the `--debug` log.
- Replaced the unmaintained date and time library chrono with jiff.
- Observation times in the log and in error messages are in UTC, such as
  `2026-10-20T08:15:00Z`.
- Library: `chrono` types are no longer re-exported. `SignedDuration` and
  `Timestamp` of `jiff` are.

### Fixed

- The commit shown in the `--debug` log is always the one that was built. It could
  be an older one.

## [1.5.0] - 2026-10-20

### Added

- MQTT over TLS with `--mqtt-tls`, and `--mqtt-tls-ca` for a private CA bundle.
- `--mqtt-client-id` to set the MQTT client ID.
- `--mqtt-timeout-secs` (default 15), a deadline for the whole MQTT operation.
- `--fmi-max-age-mins` (default 1440) to reject stale observations. Timestamps
  more than five minutes in the future are rejected too.
- `--fmi-max-body-bytes` (default 2 MiB) to limit the decompressed response size.
- `RUST_LOG` support for log filtering.
- Unit and integration tests using XML fixtures and local mock servers.

### Changed

- **MQTT failures now give a nonzero exit status**; earlier they were only logged.
- The default MQTT topic follows the station, `fmi_temp/<fmi-sid>`, instead of
  always being `fmi_temp/101118`.
- Each run uses a unique MQTT client ID and a clean session, instead of the fixed
  ID `fmi_get_temp` and a persistent session.
- The reading is selected by station, `t2m` parameter and newest timestamp,
  instead of being the last value in the first time series of the response.
- A missing, invalid or conflicting newest reading is an error.
- Options are validated before anything is fetched. The station ID must be a
  positive integer, and an MQTT username and password must be given together.
- FMI responses must have an XML content type. `application/xml` and `+xml`
  types are now accepted; other `text/*` types no longer are.
- Library: `OptsCommon::mqtt_topic` is now an `Option`, `start_pgm` returns a
  `Result`, and the glob re-exports of `chrono` and `tracing` are now explicit lists.

### Fixed

- Log output goes to stderr, so stdout holds only the temperature.

### Security

- FMI is queried over HTTPS by default, and certificates are validated. Earlier
  versions used plain HTTP and accepted invalid certificates.

Commits: "Refactoring, improve robustness" (1e92038)

## [1.4.7] - 2026-06-14

- Documented a workaround for a `brotli` 8.0.3 build failure in `Cargo.toml`.

Commits: "pffft" (e5f1d56)

## [1.4.6] - 2026-06-12

- Updated `reqwest` to 0.13 and `coap` to 0.26.
- Added `AGENTS.md` and expanded the README.

Commits: "Deps & docs updates" (b501e95)

## [1.4.5] - 2026-02-15

- Updated the README and added `CLAUDE.md`. No functional changes.

Commits: "Update readme" (f4cf04f)

## [1.4.4] - 2026-01-04

- Library: `coap_send`, `mqtt_send`, `get_body` and `get_text_body` take `&str`
  instead of generic string arguments, and the no-op `OptsCommon::finalize` is gone.
- Added `rustfmt.toml`.

Commits: "tweaks" (6bfe20f)

## [1.4.3] - 2025-11-20

- Fixed panics on MQTT connection errors and on `--fmi-mins` values beyond the
  supported date range.
- Updated `coap` to 0.22.

Commits: "tweaks" (9e41876)

## [1.4.2] - 2025-09-14

- Enabled HTTP/2 and character set decoding for FMI requests.

Commits: "cargo update" (bd775e5), "tunk" (cf63f86)

## [1.4.1] - 2025-05-07

- The build script handles `build-data` calls that can fail. No functional changes.

Commits: "Tweaks" (71d4fce)

## [1.4.0] - 2025-02-21

- Moved to the Rust 2024 edition, which needs Rust 1.85 or newer.
- Updated `coap` to 0.19 and removed unused dependencies.

Commits: "Bump version, Rust 2024" (e1f9259)

## [1.3.3] - 2025-02-03

- Raised the default `--fmi-mins` from 10 to 60 minutes.

Commits: "tunk" (0fe553f)

## [1.3.2] - 2024-07-05

- Fixed the default log level: only errors are logged unless `--verbose`,
  `--debug` or `--trace` is given, as before 1.3.0.
- Updated `coap` to 0.18.
- Release builds use fat LTO and a single codegen unit.

Commits: "Tweaks" (5e03402), "cargo update" (0db5694), "Deps" (43d1e52)

## [1.3.1] - 2024-04-16

- Internal cleanup of the startup log message.

Commits: "Tweaks" (3f583aa)

## [1.3.0] - 2024-04-16

- Replaced `env_logger` with `tracing`. This moved log output from stderr to
  stdout (until 1.5.0) and made info level the default (until 1.3.2).

Commits: "cargo update" (b9c5447), "Migrate to tracing" (b17d827)

## [1.2.7] - 2024-03-01

- MQTT messages are published with the retain flag.

Commits: "retain=true" (0d8cd4a)

## [1.2.6] - 2024-02-03

- Reverted 1.2.5: the MQTT temperature is a JSON number again.

Commits: "oops" (e430737)

## [1.2.5] - 2024-02-03

- The MQTT temperature was sent as a quoted JSON string.

Commits: "Use quotes with mqtt value" (49a9b4e)

## [1.2.4] - 2024-02-03

- CoAP and MQTT publishing run concurrently, and a failure in one no longer
  stops the other. Failures are logged without affecting the exit status.

Commits: "Moar concurrent now" (d70ae1f)

## [1.2.3] - 2024-01-17

- CoAP sending is asynchronous, using `coap` 0.14. A CoAP failure ended the run
  before MQTT publishing (until 1.2.4).

Commits: "Deps" (6183abe)

## [1.2.2] - 2023-12-04

- Added MQTT authentication with `--mqtt-username` and `--mqtt-password`.
- Added `--fmi-mins` (default 10) in place of the fixed 15-minute lookback.
- Replaced `structopt` with `clap`.

Commits: "Use clap, support MQTT auth" (41d90dd)

## [1.2.1] - 2023-12-03

- Removed the short flags `-m` and `-c`; use `--mqtt-enabled` and `--coap-enabled`.
- Library: added `mqtt_send`.
- Wrote the first real README.

Commits: "Update readme" (ffc4f21), "tweaks" (9d71b02), "update readme" (35931e0),
"Edit readme" (943a61a), "Refactoring" (63ed23c)

## [1.2.0] - 2023-11-26

- Added CoAP publishing with `--coap-enabled`, `--coap-url` and `--coap-key`.
- The MQTT payload is a JSON object, `{ "temperature": 2.5 }`, instead of a bare value.
- The default MQTT topic is `fmi_temp/101118` instead of `fmi_temp`.
- Fixed MQTT publishing: the program now runs the connection and waits for the
  broker's acknowledgement. In 1.1.0 it exited without doing either.

Commits: "Cleanup" (a448295), "Add CoAP support" (845897e)

## [1.1.0] - 2023-11-26

- Added MQTT publishing with `--mqtt-enabled`, `--mqtt-host`, `--mqtt-port` and
  `--mqtt-topic`.
- Replaced the JSON configuration file with the `--fmi-url` and `--fmi-sid` options.

Commits: "Support MQTT" (c00a974)

## [1.0.1] - 2023-11-25

- First working version: fetches the latest temperature for the station set in a
  JSON configuration file and prints it.

Commits: "cargo update" (e55906d, dcbb277, 2604325), "Initial version working" (1a5f2de)

## [1.0.0] - 2023-11-23

- Project skeleton, not yet functional.

Commits: "Initial commit" (34373bb), "cargo update" (36b42ad)

[Unreleased]: https://github.com/sjm42/fmi-get-temp/compare/e5c0437...master
[1.5.2]: https://github.com/sjm42/fmi-get-temp/compare/df12036...e5c0437
[1.5.1]: https://github.com/sjm42/fmi-get-temp/compare/1e92038...df12036
[1.5.0]: https://github.com/sjm42/fmi-get-temp/compare/e5f1d56...1e92038
[1.4.7]: https://github.com/sjm42/fmi-get-temp/compare/b501e95...e5f1d56
[1.4.6]: https://github.com/sjm42/fmi-get-temp/compare/f4cf04f...b501e95
[1.4.5]: https://github.com/sjm42/fmi-get-temp/compare/6bfe20f...f4cf04f
[1.4.4]: https://github.com/sjm42/fmi-get-temp/compare/9e41876...6bfe20f
[1.4.3]: https://github.com/sjm42/fmi-get-temp/compare/cf63f86...9e41876
[1.4.2]: https://github.com/sjm42/fmi-get-temp/compare/71d4fce...cf63f86
[1.4.1]: https://github.com/sjm42/fmi-get-temp/compare/e1f9259...71d4fce
[1.4.0]: https://github.com/sjm42/fmi-get-temp/compare/0fe553f...e1f9259
[1.3.3]: https://github.com/sjm42/fmi-get-temp/compare/43d1e52...0fe553f
[1.3.2]: https://github.com/sjm42/fmi-get-temp/compare/3f583aa...43d1e52
[1.3.1]: https://github.com/sjm42/fmi-get-temp/compare/b17d827...3f583aa
[1.3.0]: https://github.com/sjm42/fmi-get-temp/compare/0d8cd4a...b17d827
[1.2.7]: https://github.com/sjm42/fmi-get-temp/compare/e430737...0d8cd4a
[1.2.6]: https://github.com/sjm42/fmi-get-temp/compare/49a9b4e...e430737
[1.2.5]: https://github.com/sjm42/fmi-get-temp/compare/d70ae1f...49a9b4e
[1.2.4]: https://github.com/sjm42/fmi-get-temp/compare/6183abe...d70ae1f
[1.2.3]: https://github.com/sjm42/fmi-get-temp/compare/41d90dd...6183abe
[1.2.2]: https://github.com/sjm42/fmi-get-temp/compare/63ed23c...41d90dd
[1.2.1]: https://github.com/sjm42/fmi-get-temp/compare/845897e...63ed23c
[1.2.0]: https://github.com/sjm42/fmi-get-temp/compare/c00a974...845897e
[1.1.0]: https://github.com/sjm42/fmi-get-temp/compare/1a5f2de...c00a974
[1.0.1]: https://github.com/sjm42/fmi-get-temp/compare/36b42ad...1a5f2de
[1.0.0]: https://github.com/sjm42/fmi-get-temp/commit/36b42ad
