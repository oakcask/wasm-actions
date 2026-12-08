# Changelog

## [0.7.4](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.7.3...wasm-actions-v0.7.4) (2026-12-08)


### Bug Fixes

* **deps:** update rust crate trybuild to 1.0.126 ([#325](https://github.com/oakcask/wasm-actions/issues/325)) ([b9f3498](https://github.com/oakcask/wasm-actions/commit/b9f34984aa31982c9f3aef7f088072e2c6f3efef))

## [0.7.3](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.7.2...wasm-actions-v0.7.3) (2026-05-05)


### Bug Fixes

* **deps:** update rust-wasm-bindgen monorepo ([#221](https://github.com/oakcask/wasm-actions/issues/221)) ([82aaf1a](https://github.com/oakcask/wasm-actions/commit/82aaf1aa0436b675d7a82c645f9400ca7bd8d046))
* use workspace dependencies ([#234](https://github.com/oakcask/wasm-actions/issues/234)) ([4691d4a](https://github.com/oakcask/wasm-actions/commit/4691d4a0a0bb61b29b208a127864fb95fb6ef4d8))

## [0.7.2](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.7.1...wasm-actions-v0.7.2) (2026-04-12)


### Bug Fixes

* **deps:** update rust crate serde_json to 1.0.149 ([#162](https://github.com/oakcask/wasm-actions/issues/162)) ([b6166a8](https://github.com/oakcask/wasm-actions/commit/b6166a8827902a0e8dd681a0a27fb19ba71ef5a2))
* **deps:** update rust-wasm-bindgen monorepo ([#173](https://github.com/oakcask/wasm-actions/issues/173)) ([e81ae53](https://github.com/oakcask/wasm-actions/commit/e81ae5328a0748fa3a48717288ccdd2bb59aa15c))
* **deps:** update rust-wasm-bindgen monorepo ([#198](https://github.com/oakcask/wasm-actions/issues/198)) ([3f66832](https://github.com/oakcask/wasm-actions/commit/3f66832a2a1840c4b5d4028b3eebdd3f2b1e43bb))
* **deps:** update rust-wasm-bindgen monorepo ([#208](https://github.com/oakcask/wasm-actions/issues/208)) ([035dd81](https://github.com/oakcask/wasm-actions/commit/035dd81de0f19393a90e7ed5bc6bdabafc9721cb))

## [0.7.1](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.7.0...wasm-actions-v0.7.1) (2026-01-04)


### Bug Fixes

* **deps:** update rust crate serde_json to 1.0.146 ([#142](https://github.com/oakcask/wasm-actions/issues/142)) ([28eddb2](https://github.com/oakcask/wasm-actions/commit/28eddb2f599ea8a24bcd5b52e1c9eb16d74f8988))
* **deps:** update rust crate serde_json to 1.0.147 ([#144](https://github.com/oakcask/wasm-actions/issues/144)) ([dd6a39b](https://github.com/oakcask/wasm-actions/commit/dd6a39b9daa84bbe19f49b7bc1306b19c4a91d61))
* **deps:** update rust crate serde_json to 1.0.148 ([#145](https://github.com/oakcask/wasm-actions/issues/145)) ([2bd38f5](https://github.com/oakcask/wasm-actions/commit/2bd38f5e857d4413cc6c3522c8a19844155d8281))
* re-export serde derive macro and serde_json ([#120](https://github.com/oakcask/wasm-actions/issues/120)) ([aa6adf8](https://github.com/oakcask/wasm-actions/commit/aa6adf83f82b18c646dee9cc9e17e702a23d362c))

## [0.7.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.6.1...wasm-actions-v0.7.0) (2025-12-03)


### ⚠ BREAKING CHANGES

* reduce dependencies needed for `wasm_action` ([#105](https://github.com/oakcask/wasm-actions/issues/105))

### Code Refactoring

* reduce dependencies needed for `wasm_action` ([#105](https://github.com/oakcask/wasm-actions/issues/105)) ([75481d7](https://github.com/oakcask/wasm-actions/commit/75481d756d758b0a391e9d29b58d52f1bdca3cff))

## [0.6.1](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.6.0...wasm-actions-v0.6.1) (2025-11-30)


### Bug Fixes

* **deps:** update rust-wasm-bindgen monorepo ([#74](https://github.com/oakcask/wasm-actions/issues/74)) ([366535d](https://github.com/oakcask/wasm-actions/commit/366535d747e9dc47390ef7e98003f42268475dbd))
* fix dependency hell ([#72](https://github.com/oakcask/wasm-actions/issues/72)) ([baecfae](https://github.com/oakcask/wasm-actions/commit/baecfae3a1ee5ef9217ef83bd4f3d17096db6cfb))

## [0.6.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.5.0...wasm-actions-v0.6.0) (2025-11-22)


### Features

* prelude exposes Error from wasm_actions_core ([#38](https://github.com/oakcask/wasm-actions/issues/38)) ([76ee534](https://github.com/oakcask/wasm-actions/commit/76ee534e83d3a81cd6450401016dec8513075c86))

## [0.5.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.4.0...wasm-actions-v0.5.0) (2025-11-22)


### Features

* expose wasm-actions-derive from derive module ([#32](https://github.com/oakcask/wasm-actions/issues/32)) ([3568bc8](https://github.com/oakcask/wasm-actions/commit/3568bc8a8adc6811c69bbf3f3c1e41df56c6ee12))

## [0.4.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.3.0...wasm-actions-v0.4.0) (2025-11-22)


### Features

* add clear_env which setup the test environment ([#30](https://github.com/oakcask/wasm-actions/issues/30)) ([7a4d018](https://github.com/oakcask/wasm-actions/commit/7a4d018d46f5f9f8f0a050fa0f8f4924dcc70202))
* add wasm-actions-derive ([#23](https://github.com/oakcask/wasm-actions/issues/23)) ([27cc4f6](https://github.com/oakcask/wasm-actions/commit/27cc4f66b976f7c7462f0322359b97c9e4a9b8ac))

## [0.3.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.2.1...wasm-actions-v0.3.0) (2025-11-22)


### ⚠ BREAKING CHANGES

* 

### Code Refactoring

* move wasm_actions::* to wasm_actions::prelude ([#21](https://github.com/oakcask/wasm-actions/issues/21)) ([489e51e](https://github.com/oakcask/wasm-actions/commit/489e51ef9e15a4af0ddf85a61ba69d8bbd45b414))

## [0.2.1](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.2.0...wasm-actions-v0.2.1) (2025-11-14)


### Bug Fixes

* **deps:** update rust crate syn to 2.0.110 ([#14](https://github.com/oakcask/wasm-actions/issues/14)) ([99712ce](https://github.com/oakcask/wasm-actions/commit/99712cebcea49c23a41276dfb3805cd0cfb39a5c))
* **deps:** update rust-wasm-bindgen monorepo ([#16](https://github.com/oakcask/wasm-actions/issues/16)) ([cac474a](https://github.com/oakcask/wasm-actions/commit/cac474ab184e78716067db14edd6d9060469ad02))

## [0.2.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-v0.1.0...wasm-actions-v0.2.0) (2025-11-14)


### ⚠ BREAKING CHANGES

* 

### Code Refactoring

* consolidate into console module ([#12](https://github.com/oakcask/wasm-actions/issues/12)) ([ce19be9](https://github.com/oakcask/wasm-actions/commit/ce19be92562e2c299a883b53dd1480aa933f98a4))

## 0.1.0 (2025-11-13)


### Features

* add wasm-actions ([7093775](https://github.com/oakcask/wasm-actions/commit/70937758a0d8002c3dcca8e86a69f4086d8f0987))
