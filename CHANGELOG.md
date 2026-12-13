## [1.1.2](https://github.com/rjlee/actual-landg-pension/compare/v1.1.1...v1.1.2) (2026-12-13)


### Bug Fixes

* **ci:** bump Node.js to 26.13.0 for semantic-release 26 ([2b96aae](https://github.com/rjlee/actual-landg-pension/commit/2b96aaedd0b0345a02247117567d1c5067ddd5be))

## [1.1.1](https://github.com/rjlee/actual-landg-pension/compare/v1.1.0...v1.1.1) (2026-05-27)


### Bug Fixes

* prevent web UI budget badge from sticking on 'Budget downloading' after container restart ([dfa70d9](https://github.com/rjlee/actual-landg-pension/commit/dfa70d93c2311582b54d289e065679cd056ab8a0))
* resolve CI failures from eslint v10 and puppeteer 25 ESM changes ([23d016f](https://github.com/rjlee/actual-landg-pension/commit/23d016faed170e7ec14959567bf38ccca733e70b))

# [1.1.0](https://github.com/rjlee/actual-landg-pension/compare/v1.0.1...v1.1.0) (2025-11-10)


### Features

* add auth-enabled compose sample ([8a75d81](https://github.com/rjlee/actual-landg-pension/commit/8a75d814092d2a499acf4044deacde0e8ba54b16))

## [1.0.1](https://github.com/rjlee/actual-landg-pension/compare/v1.0.0...v1.0.1) (2025-11-09)


### Bug Fixes

* fixed tests and formatting ([5f30580](https://github.com/rjlee/actual-landg-pension/commit/5f30580560c68d09b74cf995c837b57a0a24eb96))

# 1.0.0 (2025-11-07)


### Bug Fixes

* add istanbul ignore comments to page function callbacks in getPensionValue ([59e9806](https://github.com/rjlee/actual-landg-pension/commit/59e9806aa31adb57ce6805c8022471a7a4c2bfa7))
* adopt new workflows ([9c97b45](https://github.com/rjlee/actual-landg-pension/commit/9c97b45f0be4087d9ae5ca570b80faa7ed86d427))
* adopt reusable workflows; gate release on CI; nightly Docker build (amd64); add GHCR cleanup; upgrade Dockerfile to Node 22 with native deps ([e39361d](https://github.com/rjlee/actual-landg-pension/commit/e39361d2e4df948459a53f14f64c88a6f37e8a13))
* allow actual-api version build artifacts ([343f99a](https://github.com/rjlee/actual-landg-pension/commit/343f99ad1a45c07fc184066e7c044a24cb555db3))
* allow mapping file load if budget is downloaded ([1114dea](https://github.com/rjlee/actual-landg-pension/commit/1114dea2c32a13eb7b8c2b22ca03e16c4f662538))
* amend container name and actual api version update ([ace65ad](https://github.com/rjlee/actual-landg-pension/commit/ace65ad6a7e3c4ee64df258c9d95d90aba618ee9))
* amend cron schedule ([25f161e](https://github.com/rjlee/actual-landg-pension/commit/25f161e905636fe1b9dddd479e807bd1ee39bf69))
* amended cron schedule ([9fd0fd3](https://github.com/rjlee/actual-landg-pension/commit/9fd0fd32cb8a3641ec8d9a64d9e7996434130125))
* correct string formatting in logging and error messages ([cb8a44a](https://github.com/rjlee/actual-landg-pension/commit/cb8a44a5cf8ae070c4400d98278dc120e22c82e4))
* enhance 2FA handling in pension value retrieval tests ([72e420a](https://github.com/rjlee/actual-landg-pension/commit/72e420a0cc9dfe4fb782c69025c464b1daecb5be))
* enhance Dockerfile for Puppeteer and update Chromium launch options ([aa42f87](https://github.com/rjlee/actual-landg-pension/commit/aa42f877a0b0d55c20f3e9f6e94b1db4b39aefaa))
* ensure budget re-download on failure to sync or download ([73e8e26](https://github.com/rjlee/actual-landg-pension/commit/73e8e264eaefc95fb44c21384afd889a4b95f3bf))
* Exclude changelog and workflow files from checking ([b3d69c8](https://github.com/rjlee/actual-landg-pension/commit/b3d69c8a3d5ecd9e9421ac7c56f2d5c11b075901))
* fix formatting ([fc14a7b](https://github.com/rjlee/actual-landg-pension/commit/fc14a7b07c724f496da7d08db0ff2f89103fb5cc))
* fix workflow file error ([ad09021](https://github.com/rjlee/actual-landg-pension/commit/ad09021f3e0743f69ac8e29f71745d20a0268051))
* Fix workflow file error ([c4874d7](https://github.com/rjlee/actual-landg-pension/commit/c4874d77bb3c53a6d803e286b26b4eb9787785c4))
* format import statements for consistency in landg-client tests ([dc129c7](https://github.com/rjlee/actual-landg-pension/commit/dc129c749e1fbc037f835203680bcd7171847994))
* implement 2FA handling in pension value retrieval process ([f7076db](https://github.com/rjlee/actual-landg-pension/commit/f7076dbeb79c08379e7782e785be95ac96346ccb))
* Implement code changes to enhance functionality and improve performance ([4353d63](https://github.com/rjlee/actual-landg-pension/commit/4353d6354bc4d1ad417f2d7042093a73625e15d4))
* improve budget initialization and retry logic in UI server ([87d454b](https://github.com/rjlee/actual-landg-pension/commit/87d454bc11305772bfdaf92a24b3f61bb3e8c889))
* improve budget initialization logic and logging in UI server ([cbe33b7](https://github.com/rjlee/actual-landg-pension/commit/cbe33b77095883725b150daac7e5390855974dbd))
* improve budget reopening logic in startWebUi function ([a0b402a](https://github.com/rjlee/actual-landg-pension/commit/a0b402a07325e6e8115b8e08fcc02be30daae621))
* improved signal heandling and structured logging ([550ecc0](https://github.com/rjlee/actual-landg-pension/commit/550ecc092ae8ee5303b2675836ff62c12ff98aa0))
* **lint:** drop unused catch params ([97fd73b](https://github.com/rjlee/actual-landg-pension/commit/97fd73bfa6fdcd9a73253bf23f6f629f6b829ae4))
* **lint:** drop unused catch params ([7d2d83c](https://github.com/rjlee/actual-landg-pension/commit/7d2d83cc893cc61c78d9899e02684d96bdfe9e34))
* move dry run to false ([07b5176](https://github.com/rjlee/actual-landg-pension/commit/07b5176f5b587268339113804b8cb82722af1c3f))
* remove unused serverState import from landg-client tests ([20798a6](https://github.com/rjlee/actual-landg-pension/commit/20798a644c7b81dbc3d384ab444196006f5fff7b))
* simplify budget directory determination in UI server ([b0f51a3](https://github.com/rjlee/actual-landg-pension/commit/b0f51a3b6eed3270500f68510778a2d4b309e3f9))
* Standardised jest configuration ([1f32fc6](https://github.com/rjlee/actual-landg-pension/commit/1f32fc67e60c3586b8df34a289a86100abad22b8))
* support actual api version specification in docker compose file ([c9bc2b0](https://github.com/rjlee/actual-landg-pension/commit/c9bc2b028e1d0881e52cc608f14512c3d3857f85))
* Updates to reflect new workflow ([186baa0](https://github.com/rjlee/actual-landg-pension/commit/186baa08fde9fd1945574a4adfca5498da1d4e78))
* Updating workflow ([d934c5f](https://github.com/rjlee/actual-landg-pension/commit/d934c5f0174fd13c8570a76bf3a3cc8052ef474d))


### Features

* add login functionality with session-based authentication ([701fe79](https://github.com/rjlee/actual-landg-pension/commit/701fe79b9f25400a9df1d84951e4c5cfba0ef0c1))
* update budget synchronization logic and environment variable names ([5151996](https://github.com/rjlee/actual-landg-pension/commit/5151996dc5218819a99eb6a5c80a09b09d3a2e1b))

## [1.1.19](https://github.com/rjlee/actual-landg-pension/compare/v1.1.18...v1.1.19) (2025-11-06)


### Bug Fixes

* improved signal heandling and structured logging ([550ecc0](https://github.com/rjlee/actual-landg-pension/commit/550ecc092ae8ee5303b2675836ff62c12ff98aa0))

## [1.1.18](https://github.com/rjlee/actual-landg-pension/compare/v1.1.17...v1.1.18) (2025-11-06)


### Bug Fixes

* fix formatting ([fc14a7b](https://github.com/rjlee/actual-landg-pension/commit/fc14a7b07c724f496da7d08db0ff2f89103fb5cc))
* Standardised jest configuration ([1f32fc6](https://github.com/rjlee/actual-landg-pension/commit/1f32fc67e60c3586b8df34a289a86100abad22b8))

## [1.1.17](https://github.com/rjlee/actual-landg-pension/compare/v1.1.16...v1.1.17) (2025-11-05)


### Bug Fixes

* Updating workflow ([d934c5f](https://github.com/rjlee/actual-landg-pension/commit/d934c5f0174fd13c8570a76bf3a3cc8052ef474d))

## [1.1.16](https://github.com/rjlee/actual-landg-pension/compare/v1.1.15...v1.1.16) (2025-11-05)


### Bug Fixes

* Updates to reflect new workflow ([186baa0](https://github.com/rjlee/actual-landg-pension/commit/186baa08fde9fd1945574a4adfca5498da1d4e78))

## [1.1.15](https://github.com/rjlee/actual-landg-pension/compare/v1.1.14...v1.1.15) (2025-11-05)


### Bug Fixes

* adopt new workflows ([9c97b45](https://github.com/rjlee/actual-landg-pension/commit/9c97b45f0be4087d9ae5ca570b80faa7ed86d427))
* move dry run to false ([07b5176](https://github.com/rjlee/actual-landg-pension/commit/07b5176f5b587268339113804b8cb82722af1c3f))

## [1.1.14](https://github.com/rjlee/actual-landg-pension/compare/v1.1.13...v1.1.14) (2025-11-04)


### Bug Fixes

* adopt reusable workflows; gate release on CI; nightly Docker build (amd64); add GHCR cleanup; upgrade Dockerfile to Node 22 with native deps ([e39361d](https://github.com/rjlee/actual-landg-pension/commit/e39361d2e4df948459a53f14f64c88a6f37e8a13))
* Exclude changelog and workflow files from checking ([b3d69c8](https://github.com/rjlee/actual-landg-pension/commit/b3d69c8a3d5ecd9e9421ac7c56f2d5c11b075901))
* fix workflow file error ([ad09021](https://github.com/rjlee/actual-landg-pension/commit/ad09021f3e0743f69ac8e29f71745d20a0268051))
* Fix workflow file error ([c4874d7](https://github.com/rjlee/actual-landg-pension/commit/c4874d77bb3c53a6d803e286b26b4eb9787785c4))

## [1.1.13](https://github.com/rjlee/actual-landg-pension/compare/v1.1.12...v1.1.13) (2025-11-03)


### Bug Fixes

* amended cron schedule ([9fd0fd3](https://github.com/rjlee/actual-landg-pension/commit/9fd0fd32cb8a3641ec8d9a64d9e7996434130125))

## [1.1.12](https://github.com/rjlee/actual-landg-pension/compare/v1.1.11...v1.1.12) (2025-11-03)


### Bug Fixes

* amend cron schedule ([25f161e](https://github.com/rjlee/actual-landg-pension/commit/25f161e905636fe1b9dddd479e807bd1ee39bf69))

## [1.1.11](https://github.com/rjlee/actual-landg-pension/compare/v1.1.10...v1.1.11) (2025-11-02)


### Bug Fixes

* support actual api version specification in docker compose file ([c9bc2b0](https://github.com/rjlee/actual-landg-pension/commit/c9bc2b028e1d0881e52cc608f14512c3d3857f85))

## [1.1.10](https://github.com/rjlee/actual-landg-pension/compare/v1.1.9...v1.1.10) (2025-11-02)


### Bug Fixes

* allow actual-api version build artifacts ([343f99a](https://github.com/rjlee/actual-landg-pension/commit/343f99ad1a45c07fc184066e7c044a24cb555db3))

## [1.1.9](https://github.com/rjlee/actual-landg-pension/compare/v1.1.8...v1.1.9) (2025-11-02)


### Bug Fixes

* amend container name and actual api version update ([ace65ad](https://github.com/rjlee/actual-landg-pension/commit/ace65ad6a7e3c4ee64df258c9d95d90aba618ee9))

## [1.1.8](https://github.com/rjlee/actual-landg-pension/compare/v1.1.7...v1.1.8) (2025-08-11)


### Bug Fixes

* add istanbul ignore comments to page function callbacks in getPensionValue ([59e9806](https://github.com/rjlee/actual-landg-pension/commit/59e9806aa31adb57ce6805c8022471a7a4c2bfa7))
* enhance Dockerfile for Puppeteer and update Chromium launch options ([aa42f87](https://github.com/rjlee/actual-landg-pension/commit/aa42f877a0b0d55c20f3e9f6e94b1db4b39aefaa))

## [1.1.7](https://github.com/rjlee/actual-landg-pension/compare/v1.1.6...v1.1.7) (2025-08-09)


### Bug Fixes

* improve budget reopening logic in startWebUi function ([a0b402a](https://github.com/rjlee/actual-landg-pension/commit/a0b402a07325e6e8115b8e08fcc02be30daae621))

## [1.1.6](https://github.com/rjlee/actual-landg-pension/compare/v1.1.5...v1.1.6) (2025-08-08)


### Bug Fixes

* enhance 2FA handling in pension value retrieval tests ([72e420a](https://github.com/rjlee/actual-landg-pension/commit/72e420a0cc9dfe4fb782c69025c464b1daecb5be))
* format import statements for consistency in landg-client tests ([dc129c7](https://github.com/rjlee/actual-landg-pension/commit/dc129c749e1fbc037f835203680bcd7171847994))
* implement 2FA handling in pension value retrieval process ([f7076db](https://github.com/rjlee/actual-landg-pension/commit/f7076dbeb79c08379e7782e785be95ac96346ccb))
* remove unused serverState import from landg-client tests ([20798a6](https://github.com/rjlee/actual-landg-pension/commit/20798a644c7b81dbc3d384ab444196006f5fff7b))

## [1.1.5](https://github.com/rjlee/actual-landg-pension/compare/v1.1.4...v1.1.5) (2025-07-30)


### Bug Fixes

* improve budget initialization logic and logging in UI server ([cbe33b7](https://github.com/rjlee/actual-landg-pension/commit/cbe33b77095883725b150daac7e5390855974dbd))
* simplify budget directory determination in UI server ([b0f51a3](https://github.com/rjlee/actual-landg-pension/commit/b0f51a3b6eed3270500f68510778a2d4b309e3f9))

## [1.1.4](https://github.com/rjlee/actual-landg-pension/compare/v1.1.3...v1.1.4) (2025-07-30)


### Bug Fixes

* ensure budget re-download on failure to sync or download ([73e8e26](https://github.com/rjlee/actual-landg-pension/commit/73e8e264eaefc95fb44c21384afd889a4b95f3bf))

## [1.1.3](https://github.com/rjlee/actual-landg-pension/compare/v1.1.2...v1.1.3) (2025-07-17)


### Bug Fixes

* improve budget initialization and retry logic in UI server ([87d454b](https://github.com/rjlee/actual-landg-pension/commit/87d454bc11305772bfdaf92a24b3f61bb3e8c889))

## [1.1.2](https://github.com/rjlee/actual-landg-pension/compare/v1.1.1...v1.1.2) (2025-07-06)


### Bug Fixes

* allow mapping file load if budget is downloaded ([1114dea](https://github.com/rjlee/actual-landg-pension/commit/1114dea2c32a13eb7b8c2b22ca03e16c4f662538))

## [1.1.1](https://github.com/rjlee/actual-landg-pension/compare/v1.1.0...v1.1.1) (2025-07-05)


### Bug Fixes

* Implement code changes to enhance functionality and improve performance ([4353d63](https://github.com/rjlee/actual-landg-pension/commit/4353d6354bc4d1ad417f2d7042093a73625e15d4))

# [1.1.0](https://github.com/rjlee/actual-landg-pension/compare/v1.0.0...v1.1.0) (2025-06-27)


### Bug Fixes

* correct string formatting in logging and error messages ([cb8a44a](https://github.com/rjlee/actual-landg-pension/commit/cb8a44a5cf8ae070c4400d98278dc120e22c82e4))


### Features

* update budget synchronization logic and environment variable names ([5151996](https://github.com/rjlee/actual-landg-pension/commit/5151996dc5218819a99eb6a5c80a09b09d3a2e1b))

# 1.0.0 (2025-06-25)


### Features

* add login functionality with session-based authentication ([701fe79](https://github.com/rjlee/actual-landg-pension/commit/701fe79b9f25400a9df1d84951e4c5cfba0ef0c1))
