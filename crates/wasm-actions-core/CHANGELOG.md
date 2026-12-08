# Changelog

## [0.11.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-core-v0.10.2...wasm-actions-core-v0.11.0) (2026-12-08)


### ⚠ BREAKING CHANGES

* removes unused WriteOption, CreateWriteStreamOption, CreateReadStreamOption

### Bug Fixes

* **deps:** update rust crate trybuild to 1.0.126 ([#325](https://github.com/oakcask/wasm-actions/issues/325)) ([b9f3498](https://github.com/oakcask/wasm-actions/commit/b9f34984aa31982c9f3aef7f088072e2c6f3efef))
* reference count FileHandle and close on droppped ([#247](https://github.com/oakcask/wasm-actions/issues/247)) ([a7997b3](https://github.com/oakcask/wasm-actions/commit/a7997b37a71a10e8ac3b9f3e64fda2b0a1fea9cb))
* remove WriteOption ([#249](https://github.com/oakcask/wasm-actions/issues/249)) ([808ae02](https://github.com/oakcask/wasm-actions/commit/808ae02c44dc303666daab0bde7be878434bc1b8))

## [0.10.2](https://github.com/oakcask/wasm-actions/compare/wasm-actions-core-v0.10.1...wasm-actions-core-v0.10.2) (2026-05-05)


### Bug Fixes

* **deps:** update rust crate tokio to 1.52.0 ([#229](https://github.com/oakcask/wasm-actions/issues/229)) ([9bf1ca5](https://github.com/oakcask/wasm-actions/commit/9bf1ca53e9ea695b9d4dd3bbaea9eaa647529384))
* **deps:** update rust crate tokio to 1.52.1 ([#231](https://github.com/oakcask/wasm-actions/issues/231)) ([bb67027](https://github.com/oakcask/wasm-actions/commit/bb67027cdc5184f7305c81241a19d1bd4af056ea))
* **deps:** update rust-wasm-bindgen monorepo ([#221](https://github.com/oakcask/wasm-actions/issues/221)) ([82aaf1a](https://github.com/oakcask/wasm-actions/commit/82aaf1aa0436b675d7a82c645f9400ca7bd8d046))
* use workspace dependencies ([#234](https://github.com/oakcask/wasm-actions/issues/234)) ([4691d4a](https://github.com/oakcask/wasm-actions/commit/4691d4a0a0bb61b29b208a127864fb95fb6ef4d8))

## [0.10.1](https://github.com/oakcask/wasm-actions/compare/wasm-actions-core-v0.10.0...wasm-actions-core-v0.10.1) (2026-04-12)


### Bug Fixes

* **deps:** update rust crate tokio to 1.50.0 ([#203](https://github.com/oakcask/wasm-actions/issues/203)) ([c958083](https://github.com/oakcask/wasm-actions/commit/c958083d650b84f0d0e47f2ff5f4e53bb4bddb87))
* **deps:** update rust crate tokio to 1.51.0 ([#211](https://github.com/oakcask/wasm-actions/issues/211)) ([a4a2a65](https://github.com/oakcask/wasm-actions/commit/a4a2a6541d11ac6399a9db6cde3deafbf13be787))
* **deps:** update rust crate tokio to 1.51.1 ([#214](https://github.com/oakcask/wasm-actions/issues/214)) ([597fc38](https://github.com/oakcask/wasm-actions/commit/597fc38235156b060a7e89e638f44b6dea559e9c))
* **deps:** update rust-wasm-bindgen monorepo ([#173](https://github.com/oakcask/wasm-actions/issues/173)) ([e81ae53](https://github.com/oakcask/wasm-actions/commit/e81ae5328a0748fa3a48717288ccdd2bb59aa15c))
* **deps:** update rust-wasm-bindgen monorepo ([#198](https://github.com/oakcask/wasm-actions/issues/198)) ([3f66832](https://github.com/oakcask/wasm-actions/commit/3f66832a2a1840c4b5d4028b3eebdd3f2b1e43bb))
* **deps:** update rust-wasm-bindgen monorepo ([#208](https://github.com/oakcask/wasm-actions/issues/208)) ([035dd81](https://github.com/oakcask/wasm-actions/commit/035dd81de0f19393a90e7ed5bc6bdabafc9721cb))

## [0.10.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-core-v0.9.0...wasm-actions-core-v0.10.0) (2026-01-04)


### ⚠ BREAKING CHANGES

* removes io::WritableStream from wasm-actions-node-sys.

### Bug Fixes

* **deps:** update rust crate tokio to 1.49.0 ([#155](https://github.com/oakcask/wasm-actions/issues/155)) ([4a5a266](https://github.com/oakcask/wasm-actions/commit/4a5a266982cae2008ce58d200789c4e36b391486))
* fix wrongly typed stream API ([#124](https://github.com/oakcask/wasm-actions/issues/124)) ([c75495f](https://github.com/oakcask/wasm-actions/commit/c75495f3bb7285f007aa810b6cef876b6c106360))

## [0.9.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-core-v0.8.0...wasm-actions-core-v0.9.0) (2025-12-03)


### ⚠ BREAKING CHANGES

* from_promise is now associated function of JoinHandle ([#97](https://github.com/oakcask/wasm-actions/issues/97))

### Bug Fixes

* unecessary allocation ([#94](https://github.com/oakcask/wasm-actions/issues/94)) ([ee9357f](https://github.com/oakcask/wasm-actions/commit/ee9357f5d5a8b0a54e4310ad1a3597dd3a125b94))


### Code Refactoring

* from_promise is now associated function of JoinHandle ([#97](https://github.com/oakcask/wasm-actions/issues/97)) ([ee53204](https://github.com/oakcask/wasm-actions/commit/ee53204ca2a5c8fc1cdcba620f487c6110fdcac2))

## [0.8.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-core-v0.7.0...wasm-actions-core-v0.8.0) (2025-12-01)


### ⚠ BREAKING CHANGES

* move Node library bindings to node-sys ([#90](https://github.com/oakcask/wasm-actions/issues/90))

### Code Refactoring

* move Node library bindings to node-sys ([#90](https://github.com/oakcask/wasm-actions/issues/90)) ([c228303](https://github.com/oakcask/wasm-actions/commit/c228303207b1720e2b4e9c3ab024e003f8f84cd8))

## [0.7.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-core-v0.6.0...wasm-actions-core-v0.7.0) (2025-11-30)


### ⚠ BREAKING CHANGES

* fs::open_append, fs::create_exclusive and apromise::Promise are removed from wasm-actions-core.

### Features

* add read_to_string ([#86](https://github.com/oakcask/wasm-actions/issues/86)) ([e5e91aa](https://github.com/oakcask/wasm-actions/commit/e5e91aa12559610f5c6168a10dc054e48647f1e0))
* File implements AsyncRead ([#85](https://github.com/oakcask/wasm-actions/issues/85)) ([ebbe13a](https://github.com/oakcask/wasm-actions/commit/ebbe13a961483fdf586cfc626aa984546ec91652))
* implement File and write operation ([#80](https://github.com/oakcask/wasm-actions/issues/80)) ([6434863](https://github.com/oakcask/wasm-actions/commit/643486381e53d58fa8433adfdd65ebdfc07a9e00))
* support conversion JsError to wasm-actions-core Error ([#82](https://github.com/oakcask/wasm-actions/issues/82)) ([32da971](https://github.com/oakcask/wasm-actions/commit/32da971f84657c322dd44a09783dbfe478057b21))


### Bug Fixes

* **deps:** update rust-wasm-bindgen monorepo ([#74](https://github.com/oakcask/wasm-actions/issues/74)) ([366535d](https://github.com/oakcask/wasm-actions/commit/366535d747e9dc47390ef7e98003f42268475dbd))

## [0.2.0](https://github.com/oakcask/wasm-actions/compare/wasm-actions-core-v0.1.1...wasm-actions-core-v0.2.0) (2025-11-22)


### ⚠ BREAKING CHANGES

* `env::temp_dir()` changed to return Node's `os.tmpdir()` instead.

### Features

* add clear_env which setup the test environment ([#30](https://github.com/oakcask/wasm-actions/issues/30)) ([7a4d018](https://github.com/oakcask/wasm-actions/commit/7a4d018d46f5f9f8f0a050fa0f8f4924dcc70202))
* add env::remove_var() and env::iter() ([#27](https://github.com/oakcask/wasm-actions/issues/27)) ([1cf5688](https://github.com/oakcask/wasm-actions/commit/1cf56881d0ed884c1424e009be2d0deff4a39565))
* add env::runner_temp_dir() ([#29](https://github.com/oakcask/wasm-actions/issues/29)) ([e8bde77](https://github.com/oakcask/wasm-actions/commit/e8bde77300b07ab112704f06a05122dc3c3e8b66))


### Bug Fixes

* address std::io::Write reimported error ([#31](https://github.com/oakcask/wasm-actions/issues/31)) ([cb73f5f](https://github.com/oakcask/wasm-actions/commit/cb73f5f14645df9edc146d00ffc35daa41df5a97))

## [0.1.1](https://github.com/oakcask/wasm-actions/compare/wasm-actions-core-v0.1.0...wasm-actions-core-v0.1.1) (2025-11-14)


### Bug Fixes

* **deps:** update rust-wasm-bindgen monorepo ([#16](https://github.com/oakcask/wasm-actions/issues/16)) ([cac474a](https://github.com/oakcask/wasm-actions/commit/cac474ab184e78716067db14edd6d9060469ad02))

## 0.1.0 (2025-11-13)


### Features

* add wasm-actions ([7093775](https://github.com/oakcask/wasm-actions/commit/70937758a0d8002c3dcca8e86a69f4086d8f0987))
