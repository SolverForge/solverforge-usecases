# Changelog

All notable changes to this use case are documented in this file.
## [3.0.8](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@3.0.7...solverforge-hospital@3.0.8) (2026-12-10)


### Bug Fixes

* **hospital:** target SolverForge 0.32.2 ([cd5cbef](https://github.com/SolverForge/solverforge-usecases/commit/cd5cbef3c0c9eb4b50106287734fb82684aea9af))


## [3.0.7](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@3.0.6...solverforge-hospital@3.0.7) (2026-12-09)


### Bug Fixes

* **hospital:** target SolverForge 0.32.1 ([9bd2813](https://github.com/SolverForge/solverforge-usecases/commit/9bd2813a9fb80e86970e5fb5f4d64686fdc2ebb6))


## [3.0.6](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@3.0.5...solverforge-hospital@3.0.6) (2026-11-18)


### Bug Fixes

* **e2e:** install Playwright 1.65.1 so browser checks run on Ubuntu 26.04 ([3e0e5f7](https://github.com/SolverForge/solverforge-usecases/commit/3e0e5f7f71d4cb4d2cf3d76d029fd99d690cafb9))


## [3.0.5](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@3.0.4...solverforge-hospital@3.0.5) (2026-11-18)


### Bug Fixes

* **hospital:** target SolverForge 0.31.2 ([7b19da4](https://github.com/SolverForge/solverforge-usecases/commit/7b19da4f084964f9f2dfd3ea65e8f33f5c1a0786))


## [3.0.4](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@3.0.3...solverforge-hospital@3.0.4) (2026-11-11)


### Bug Fixes

* **runtime:** target SolverForge 0.26.1 across the bundle ([e88bc0e](https://github.com/SolverForge/solverforge-usecases/commit/e88bc0e2f9cee2d24d18be223dc38b740570061a)), closes #8


## [3.0.3](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@3.0.2...solverforge-hospital@3.0.3) (2026-11-10)


### Bug Fixes

* **runtime:** target SolverForge 0.26.0 across the bundle ([75f505b](https://github.com/SolverForge/solverforge-usecases/commit/75f505b31645023a6e22278534ec6d867ea17803))


## [3.0.2](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@3.0.1...solverforge-hospital@3.0.2) (2026-11-10)


### Bug Fixes

* **runtime:** target SolverForge 0.25.1 across the bundle ([093fc61](https://github.com/SolverForge/solverforge-usecases/commit/093fc61c49983df6d6f0c0b3ba68408439a77869))


## [3.0.1](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@3.0.0...solverforge-hospital@3.0.1) (2026-11-09)


### Bug Fixes

* **runtime:** target SolverForge 0.25.0 across the bundle ([0ffbf64](https://github.com/SolverForge/solverforge-usecases/commit/0ffbf64b997b7c80279202f5c1690c62b463146d))


## [3.0.0](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@2.0.12...solverforge-hospital@3.0.0) (2026-11-03)


### ⚠ BREAKING CHANGES

* **hospital:** /jobs/{id}/analysis reports constraint names as module ids (e.g. "minimum_rest") instead of display labels.
* **analysis:** analysis constraints report a numeric `weightMultiplier` instead of the `weight` string, and flightcrew, furnace and orders selector telemetry no longer carries `conflictRepair*` counters.

### Features

* **analysis:** report the constraint weightMultiplier on SolverForge 0.24.0 ([e86f8ce](https://github.com/SolverForge/solverforge-usecases/commit/e86f8ce293997118faf42cc173b757f4b614bc1f))


### Bug Fixes

* **build:** make every app's browser tests run from a standalone clone ([2dab038](https://github.com/SolverForge/solverforge-usecases/commit/2dab038c4de559a6e80b0134fd16e86ff170f9dc))
* **build:** run slow acceptance solves in the release profile ([6c279ef](https://github.com/SolverForge/solverforge-usecases/commit/6c279eff404d49015f1f8dca6349492b54de9ea2))
* **hospital:** pass solverforge check and keep readable constraint labels ([fcd0cde](https://github.com/SolverForge/solverforge-usecases/commit/fcd0cde3e0e69f100f1cbf63de6048b940b3623a))
* **runtime:** target SolverForge 0.24.0 across the bundle ([32c9e75](https://github.com/SolverForge/solverforge-usecases/commit/32c9e75a3462a07c0d4e87f5e677c76c5dd8adda))


## [2.0.12](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@2.0.11...solverforge-hospital@2.0.12) (2026-10-27)


### Bug Fixes

* **e2e:** honor Cargo target directory in browser servers ([556cc7a](https://github.com/SolverForge/solverforge-usecases/commit/556cc7aedeff3eaaa821917f72f4f596c98eb52a))
* **runtime:** target SolverForge 0.23.0 across the bundle ([836d2b9](https://github.com/SolverForge/solverforge-usecases/commit/836d2b9d5b3d6ede6f69f2e6b6fc2920121314cb))


## [2.0.11](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@solverforge-hospital@2.0.10...solverforge-hospital@solverforge-hospital@2.0.11) (2026-10-18)


### Bug Fixes

* **runtime:** target SolverForge 0.22.0 across the bundle ([36303f3](https://github.com/SolverForge/solverforge-usecases/commit/36303f3f059b78e5618f61ebb7c920c80c5c115f))


## [2.0.10](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@solverforge-hospital@2.0.9...solverforge-hospital@solverforge-hospital@2.0.10) (2026-10-15)


### Bug Fixes

* **runtime:** target SolverForge 0.21.3 across the bundle ([9a87be4](https://github.com/SolverForge/solverforge-usecases/commit/9a87be40f5797a8c95d8b33b6af392497457a99a))


## [2.0.9](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-hospital@solverforge-hospital@2.0.8...solverforge-hospital@solverforge-hospital@2.0.9) (2026-10-14)


### Bug Fixes

* **runtime:** target SolverForge 0.21.0 across the bundle ([0c9732b](https://github.com/SolverForge/solverforge-usecases/commit/0c9732bb9a4546adbd1859f2974c16ffe0551b41))
* **runtime:** target SolverForge 0.21.2 across the bundle ([7a614c3](https://github.com/SolverForge/solverforge-usecases/commit/7a614c34a6614c1d649edee6426cfd459400e03d))


## 2.0.8 (2026-09-27)


### Bug Fixes

* **hospital:** target SolverForge 0.19.7 and solverforge-ui 0.9.0 6b9d3aa

## 2.0.7 (2026-08-13)

### Maintenance

* **release:** target SolverForge 0.19.4.

## 2.0.6 (2026-07-29)

### Maintenance

* **release:** target SolverForge 0.19.3.

## 2.0.5 (2026-07-17)


### Bug Fixes

* **hospital:** target SolverForge 0.19.0 88f38bd

## 2.0.4 (2026-07-13)

### Maintenance

* **release:** target SolverForge 0.18.0.
* **tests:** align zero-work retained-job coverage with the unified solver lifecycle.
* **docs:** align CI, browser boot, event payload, and solver-policy descriptions with code.
* **metadata:** use the canonical uppercase `LARGE` demo id.

## 2.0.3 (2026-06-16)

### Maintenance

* **release:** target SolverForge 0.17.1 and solverforge-cli 2.2.2.
* **metadata:** publish the hospital facts, entities, variables, and constraints in app metadata.

## 2.0.2 (2026-05-28)

### Maintenance

* **release:** target SolverForge 0.15.0.

## 2.0.1 (2026-05-16)

### Maintenance

* **release:** target SolverForge 0.14.1.

## 2.0.0 (2026-05-14)

### Maintenance

* **release:** set the public app release line to 2.0.0 across Cargo metadata and release validation.

## 1.0.2 (2026-05-14)

### Maintenance

* **release:** align the bundled app with SolverForge 0.13.1 and solverforge-ui 0.6.5.
* **docs:** standardize the use-case README and add beginner-facing SolverForge maintenance notes.

## 1.0.1 (2026-04-26)


### Features

* **app:** add hospital scheduling application b7e7f16


### Bug Fixes

* **space:** satisfy Hugging Face metadata validation 470faf8
