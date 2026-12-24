# Changelog

## [1.2.5](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.2.4...v1.2.5) (2026-12-24)


### Bug Fixes

* **deps:** update dependency kubernetes-asyncio to v37 ([#362](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/362)) ([c4680ad](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/c4680ad26941badcf20ebdb17720596f447c6009))

## [1.2.4](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.2.3...v1.2.4) (2026-11-28)


### Bug Fixes

* skip pguser secrets without a database ([#350](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/350)) ([eb74816](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/eb7481608420f9b1691f6dd773d7b45cd52b6bd1))

## [1.2.3](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.2.2...v1.2.3) (2026-11-28)


### Bug Fixes

* **deps:** update dependency kopf to v1.45.2 ([#318](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/318)) ([97425ec](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/97425ecd1bcb7dbbabc4dfce8e0afc398b4e1219))
* **renovate:** remove invalid uv manager from packageRules ([1ae5f28](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/1ae5f28a8967a0dff59bb9b1f7e1756d20a61ff7))

## [1.2.2](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.2.1...v1.2.2) (2026-10-18)


### Bug Fixes

* **deps:** update python ([#279](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/279)) ([5e64d40](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/5e64d404859521cd8743e8e66b2b748a9c2c57a7))
* use PostgresCluster v1 API ([#308](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/308)) ([e75dde8](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/e75dde8d0ddc6f4462759f2b82a081466c1af5d2))

## [1.2.1](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.2.0...v1.2.1) (2026-10-14)


### Bug Fixes

* do not re-run all pguser secrets on the first opt-in observation ([#301](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/301)) ([976673b](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/976673b812a439b9eb310e9a9a3885413eff5283))

## [1.2.0](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.1.4...v1.2.0) (2026-10-14)


### Features

* opt-in pgbouncer CONNECT and public schema grants per user ([#296](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/296)) ([7975d41](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/7975d41971c3fcbb6e8382241beddb47433951b9)), closes [#20](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/20)
* report applied and failed grants as events on the PostgresCluster ([#300](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/300)) ([2bd8846](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/2bd8846230f7d3b3acdd32e5de908d0e169cd046))


### Bug Fixes

* keep pguser credentials out of the diff-base annotation ([#299](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/299)) ([2f4ced6](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/2f4ced655ee031e457ef6ed15cc6483caf4ec6e9))

## [1.1.4](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.1.3...v1.1.4) (2026-06-29)


### Bug Fixes

* **deps:** update dependency kopf to v1.44.6 ([#191](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/191)) ([1431667](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/1431667a27bd911503c2f20967ffcbe3b6ecf6ba))
* **deps:** update dependency kubernetes-asyncio to v36 ([#200](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/200)) ([25dda14](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/25dda148882aa293582aa98a8d6dade7a848d9e1))

## [1.1.3](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.1.2...v1.1.3) (2026-06-11)


### Bug Fixes

* **deps:** update dependency kopf to v1.44.0 ([#151](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/151)) ([5a49f69](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/5a49f696e10edcc011705b72cf808fb8e639ca49))
* **deps:** update dependency kopf to v1.44.1 ([#154](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/154)) ([8cf3299](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/8cf32997098ca17fa482936125746f2466732194))
* **deps:** update dependency kopf to v1.44.2 ([#156](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/156)) ([e91ae08](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/e91ae0895a8f8026d25ee50ed95dc49285ead417))
* **deps:** update dependency kopf to v1.44.3 ([#159](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/159)) ([76de00a](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/76de00aebb073d5ad305ba9e1989fcf66d3c5348))
* **deps:** update dependency kopf to v1.44.4 ([#162](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/162)) ([29b948e](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/29b948eb317b5645a807cf82e4e0748d7b684638))
* **deps:** update dependency kopf to v1.44.5 ([#164](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/164)) ([453dd02](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/453dd02dc223dd02d205068c6c4545d1e2e192b9))

## [1.1.2](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.1.1...v1.1.2) (2026-03-02)


### Bug Fixes

* **deps:** update dependency kubernetes-asyncio to v35.0.1 ([#131](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/131)) ([f85c524](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/f85c5241464ca14fc33131aaf22f9a4f075658df))
* **namespace-scope:** disable scanning on kopf startup ([#135](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/135)) ([3cb1ad7](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/3cb1ad772c0637b09983f1c69e275bc3e1c6d317))

## [1.1.1](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.1.0...v1.1.1) (2026-02-20)


### Bug Fixes

* **deps:** update dependency kopf to v1.40.0 ([#100](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/100)) ([07f614b](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/07f614bb63f26e91103a6907e3f5352ae950a713))
* **deps:** update dependency kopf to v1.41.1 ([#111](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/111)) ([179436e](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/179436ed6fb001c31249c83964bb68ac7cbb1223))
* **deps:** update dependency kopf to v1.42.4 ([#116](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/116)) ([9e6188d](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/9e6188d177787dfaa3aee992399b7e8e7f3d914c))
* **deps:** update dependency kopf to v1.43.0 ([#120](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/120)) ([726c226](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/726c226756914eeeef910bc9c9b6e7d601331f6d))
* **deps:** update dependency kubernetes-asyncio to v34 ([#104](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/104)) ([f742ab5](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/f742ab551b524384825397f356dc47ddfb65bdc8))
* **deps:** update dependency kubernetes-asyncio to v35 ([#124](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/124)) ([0dc8cba](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/0dc8cba83b817b61c94d98dc7b46adea2bcd9243))

## [1.1.0](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.0.1...v1.1.0) (2025-12-20)


### Features

* **deps:** update to python 3.12 ([#76](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/76)) ([a7bea17](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/a7bea17a963471f53023f9923d97d9311497ba4d))


### Bug Fixes

* **deps:** update dependency asyncpg to v0.30.0 ([#33](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/33)) ([85b53a4](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/85b53a478e5b59f8e377741a7fe682bfe4fc66d1))
* **deps:** update dependency asyncpg to v0.31.0 ([#93](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/93)) ([97b08d9](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/97b08d9db8a8cb0b3601748f4ed89698b028106d))
* **deps:** update dependency kopf to v1.38.0 ([#34](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/34)) ([db3172a](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/db3172a8ac476361a0dc8c6970847af4b688f965))
* **deps:** update dependency kopf to v1.39.0 ([#97](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/97)) ([747b27a](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/747b27a146589896691315a0b212e22ffc2bac14))
* **deps:** update dependency kopf to v1.39.1 ([#99](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/99)) ([0169a3f](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/0169a3f5624af10c6ae7724bd25636defe9bf7a2))
* **deps:** update dependency kubernetes-asyncio to v32 ([#27](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/27)) ([f5b48eb](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/f5b48eb225bb9027a39e491e6c8aa59d2daff3db))
* **deps:** update dependency kubernetes-asyncio to v33 ([#62](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/62)) ([de96413](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/de964136e7972aaa2a1e5fbd265d58b4824eefe3))

## [1.0.1](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/v1.0.0...v1.0.1) (2025-07-31)


### Bug Fixes

* set correct verison on uv.lock ([dc58f42](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/dc58f42d263e55a68440068939682bbd8600ef47))
* uv.lock missing update on release-please ([839f0e6](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/839f0e68949c86e3794e3c06d50e9dcdbb8d1c0d))

## [1.0.0](https://github.com/DrummyFloyd/crunchy-userinit-controller/compare/0.0.5...v1.0.0) (2025-07-31)


### ⚠ BREAKING CHANGES

* **ns-api:** Label namespace migration requires manual manifest updates

### Features

* **docker:** remove entrypoint and configure with chart instead ([#40](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/40)) ([f1088ee](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/f1088eeb1760837843c48b3d0e9574f1fd549aec)), closes [#15](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/15) [#28](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/28)
* **ns-api:** migrate from ramblurr to drummyfloyd organization ([#18](https://github.com/DrummyFloyd/crunchy-userinit-controller/issues/18)) ([3ebdfd6](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/3ebdfd619e4d0ac75717422c88191ed55cd72dc0))


### Bug Fixes

* not tuple return just string ([6791dad](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/6791dad662a01cbd2d13b7a5d8cf185747f9692e))
* wrong var in format string error ([1a2da9f](https://github.com/DrummyFloyd/crunchy-userinit-controller/commit/1a2da9f17c4e5559600101330468e7fb19e2357c))
