# Changelog

All notable changes to this use case are documented in this file.
## [4.0.5](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@4.0.4...solverforge-furnace@4.0.5) (2026-12-10)


### Bug Fixes

* **furnace:** target SolverForge 0.32.2 ([444e58a](https://github.com/SolverForge/solverforge-usecases/commit/444e58a59bdd37f2b89658d7ceccdd3dd675ac00))


## [4.0.4](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@4.0.3...solverforge-furnace@4.0.4) (2026-12-09)


### Bug Fixes

* **e2e:** install Playwright 1.65.1 so browser checks run on Ubuntu 26.04 ([3e0e5f7](https://github.com/SolverForge/solverforge-usecases/commit/3e0e5f7f71d4cb4d2cf3d76d029fd99d690cafb9))
* **furnace:** target SolverForge 0.32.1 ([7e3e5b8](https://github.com/SolverForge/solverforge-usecases/commit/7e3e5b85a6021d3889732d99c36a268cfc8699d9))


## [4.0.3](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@4.0.2...solverforge-furnace@4.0.3) (2026-11-18)


### Bug Fixes

* **furnace:** target SolverForge 0.31.2 ([435f4f8](https://github.com/SolverForge/solverforge-usecases/commit/435f4f8e2eed95b39fbbe6a66b062154d187c949))


## [4.0.2](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@4.0.1...solverforge-furnace@4.0.2) (2026-11-11)


### Bug Fixes

* **runtime:** target SolverForge 0.26.1 across the bundle ([e88bc0e](https://github.com/SolverForge/solverforge-usecases/commit/e88bc0e2f9cee2d24d18be223dc38b740570061a)), closes #8


## [4.0.1](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@4.0.0...solverforge-furnace@4.0.1) (2026-11-10)


### Bug Fixes

* **runtime:** target SolverForge 0.26.0 across the bundle ([75f505b](https://github.com/SolverForge/solverforge-usecases/commit/75f505b31645023a6e22278534ec6d867ea17803))


## [4.0.0](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@3.0.2...solverforge-furnace@4.0.0) (2026-11-10)


### ⚠ BREAKING CHANGES

* **furnace:** Furnace constraint ids are snake_case module names (for example `changeover_gap` instead of `changeoverGap`) in score analysis and in `GET /jobs/{id}/analysis/{constraint_name}`.

* **furnace:** adopt the solverforge-cli 4.0 project layout ([f4bb6b2](https://github.com/SolverForge/solverforge-usecases/commit/f4bb6b2217e4a66fd5020f32fb6f43190202d0e1)), closes #4


### Bug Fixes

* **runtime:** target SolverForge 0.25.1 across the bundle ([093fc61](https://github.com/SolverForge/solverforge-usecases/commit/093fc61c49983df6d6f0c0b3ba68408439a77869))


## [3.0.2](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@3.0.1...solverforge-furnace@3.0.2) (2026-11-09)


### Bug Fixes

* **furnace:** build tests without debug info ([b5152cd](https://github.com/SolverForge/solverforge-usecases/commit/b5152cd4c6461681a185f46ceb039da64ec55bf9))


## [3.0.1](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@3.0.0...solverforge-furnace@3.0.1) (2026-11-09)


### Bug Fixes

* **furnace:** split debug info so the test binary links ([0757032](https://github.com/SolverForge/solverforge-usecases/commit/0757032dd031de2fdf14ca74130c168b1da674f5))
* **runtime:** target SolverForge 0.25.0 across the bundle ([0ffbf64](https://github.com/SolverForge/solverforge-usecases/commit/0ffbf64b997b7c80279202f5c1690c62b463146d))


## [3.0.0](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@2.0.7...solverforge-furnace@3.0.0) (2026-11-03)


### ⚠ BREAKING CHANGES

* **analysis:** analysis constraints report a numeric `weightMultiplier` instead of the `weight` string, and flightcrew, furnace and orders selector telemetry no longer carries `conflictRepair*` counters.

### Features

* **analysis:** report the constraint weightMultiplier on SolverForge 0.24.0 ([e86f8ce](https://github.com/SolverForge/solverforge-usecases/commit/e86f8ce293997118faf42cc173b757f4b614bc1f))


### Bug Fixes

* **build:** make every app's browser tests run from a standalone clone ([2dab038](https://github.com/SolverForge/solverforge-usecases/commit/2dab038c4de559a6e80b0134fd16e86ff170f9dc))
* **build:** run slow acceptance solves in the release profile ([6c279ef](https://github.com/SolverForge/solverforge-usecases/commit/6c279eff404d49015f1f8dca6349492b54de9ea2))
* **runtime:** target SolverForge 0.24.0 across the bundle ([32c9e75](https://github.com/SolverForge/solverforge-usecases/commit/32c9e75a3462a07c0d4e87f5e677c76c5dd8adda))


## [2.0.7](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@2.0.6...solverforge-furnace@2.0.7) (2026-10-27)


### Bug Fixes

* **furnace:** keep the schedule-task provider within one cancel window ([6d3df8a](https://github.com/SolverForge/solverforge-usecases/commit/6d3df8ae2677939395e1c856e08dcb61dd1f8d36))


## [2.0.6](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@2.0.5...solverforge-furnace@2.0.6) (2026-10-27)


### Bug Fixes

* **e2e:** follow shared Cargo targets in remaining smoke servers ([10ba224](https://github.com/SolverForge/solverforge-usecases/commit/10ba2242ad374f410edb68c0429d437095249660))
* **runtime:** target SolverForge 0.23.0 across the bundle ([836d2b9](https://github.com/SolverForge/solverforge-usecases/commit/836d2b9d5b3d6ede6f69f2e6b6fc2920121314cb))


## [2.0.5](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@solverforge-furnace@2.0.4...solverforge-furnace@solverforge-furnace@2.0.5) (2026-10-18)


### Bug Fixes

* **runtime:** target SolverForge 0.22.0 across the bundle ([36303f3](https://github.com/SolverForge/solverforge-usecases/commit/36303f3f059b78e5618f61ebb7c920c80c5c115f))


## [2.0.4](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@solverforge-furnace@2.0.3...solverforge-furnace@solverforge-furnace@2.0.4) (2026-10-15)


### Bug Fixes

* **runtime:** target SolverForge 0.21.3 across the bundle ([9a87be4](https://github.com/SolverForge/solverforge-usecases/commit/9a87be40f5797a8c95d8b33b6af392497457a99a))


## [2.0.3](https://github.com/SolverForge/solverforge-usecases/compare/solverforge-furnace@solverforge-furnace@2.0.2...solverforge-furnace@solverforge-furnace@2.0.3) (2026-10-14)


### Bug Fixes

* **runtime:** target SolverForge 0.21.0 across the bundle ([0c9732b](https://github.com/SolverForge/solverforge-usecases/commit/0c9732bb9a4546adbd1859f2974c16ffe0551b41))
* **runtime:** target SolverForge 0.21.2 across the bundle ([7a614c3](https://github.com/SolverForge/solverforge-usecases/commit/7a614c34a6614c1d649edee6426cfd459400e03d))


## 2.0.2 (2026-09-27)


### Bug Fixes

* **furnace:** target SolverForge 0.19.7 and solverforge-ui 0.9.0 496991e

## 2.0.1 (2026-09-25)

## 2.0.0 (2026-09-18)


### Features

* **furnace:** add SolverForge heat-treatment scheduling app 5372612
