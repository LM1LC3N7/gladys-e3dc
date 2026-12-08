# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice for E3/DC in the documentation

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-29

### Fixed

- The counter guard keeps an accepted jump as a floor: a reading back under
  it is now held (never counted) until the index is back to the value
  accepted.

## [0.1.1] - 2026-10-24

### Added

- Local reading of an E3/DC home storage system (S10, Quattroporte) through
  RSCP, as the pye3dc library does: log-in with the E3/DC account, frames
  enciphered with the RSCP password (Rijndael-256, written in plain
  JavaScript), the live values and the energies of the day, every 30 s by
  default (30 to 300 s). The E3/DC portal is never contacted. Read-only.
- One device per system, its external id from its serial number: state of
  charge, battery power and grid power (signed, as read), solar power, house
  consumption, additional source, autarky, self-consumption, wallbox power
  (total and solar), and the energies of the day (solar, battery charge and
  discharge, taken from and sent into the grid, house consumption).
- The solar production index for the energy monitoring, built from the
  counter of the day and checked by the guard of gladys-p1-monitor (a jump held
  until "Accept the held index" is clicked twice, a drop never accepted: it
  corrects itself); option "Sensor
  only" against a double count.
- A refused log-in (or no readable answer to it twice in a row) stops the
  reads until the form changes, kept in `/data`; one try per click of "Test
  the connection".

[Unreleased]: https://github.com/LM1LC3N7/gladys-e3dc/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-e3dc/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-e3dc/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-e3dc/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-e3dc/releases/tag/v0.1.1
