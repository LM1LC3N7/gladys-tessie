# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Trademark notice for Tessie and Tesla (no logo: the Tessie terms restrict the use of its name and logo)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Fixed

- The User-Agent now carries the real version (it said 0.1.0).

## [0.1.1] - 2026-11-11

### Added

- Teslas of a Tessie account read through the official Tessie API (latest
  known state, never waking a car): battery levels, rated and estimated range,
  charging state, power, current and voltage, energy added, charge limit,
  plugged in, inside and outside temperatures, climate, odometer (never
  decreasing), lock, Sentry mode, doors, trunks, windows, tyre pressures and
  state.
- Lock command (the only one): sent whatever the pause or the token refusal,
  up to 3 tries in 3 minutes, kept in `/data` across a restart, then two
  follow-up reads; confirmed only by the car or by a read dated after the
  command; anything else shown to Gladys as an error. Unlock, trunks and
  charge port are refused (nothing sent).
- Car ids made from the VIN with a random key kept in Gladys and in `/data`
  (the VIN cannot be found back from them; the lock never waits for `/data`).
- Position rounded to about 100 m, off by default; turning it off erases the
  value shown.
- Freshness from Tessie's own timestamps against the `Date` of its answers:
  older values dated, values over 2 h old not published, nothing published
  twice nor as new after a restart.
- Refused token: reads stopped (persisted) until a new token or a successful
  test; 429/5xx: pause from Retry-After (1 min to 6 h, persisted); at most
  10 cars and 250 states a minute.
- "Test the connection" button; user guides in English and French.

[Unreleased]: https://github.com/LM1LC3N7/gladys-tessie/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-tessie/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-tessie/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-tessie/releases/tag/v0.1.1
