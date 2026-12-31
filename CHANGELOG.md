# Changelog

## [0.9.2](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.9.1...behavior_machines/v0.9.2) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([36b98c1](https://github.com/seuros/behavior_machines/commit/36b98c1317ce5ab7a80a7aaed20289930c728965))
* **deps:** require state-machines 0.36, behavior-machines 0.5 and matryona-machines 0.7 ([6fb4547](https://github.com/seuros/behavior_machines/commit/6fb454705d9e02b5be5ede26d0dc02dc87b5d704))

## [0.9.1](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.9.0...behavior_machines/v0.9.1) (2026-11-19)


### Performance Improvements

* bound none_earlier's stored terms with block sums past 64 bits ([1785d43](https://github.com/seuros/behavior_machines/commit/1785d437289332a04a472fdb63851d427e900571))
* lower wide composites without per-term re-normalization ([cf4974d](https://github.com/seuros/behavior_machines/commit/cf4974dd375c2accaa77e405ae319fe6b1aa0cb4))

## [0.9.0](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.8.2...behavior_machines/v0.9.0) (2026-11-17)


### ⚠ BREAKING CHANGES

* HeapTree, a growable tree sharing the fixed tree's semantics

### Features

* HeapTree, a growable tree sharing the fixed tree's semantics ([66ec67e](https://github.com/seuros/behavior_machines/commit/66ec67e4f22c0c402e52435ea7e208768326e6fb))

## [0.8.2](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.8.1...behavior_machines/v0.8.2) (2026-11-16)


### Bug Fixes

* lower deep decorator chains without recursing in post_order ([345fb13](https://github.com/seuros/behavior_machines/commit/345fb138420843714ee77b12363a4c64f3341ecb))

## [0.8.1](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.8.0...behavior_machines/v0.8.1) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([10879b6](https://github.com/seuros/behavior_machines/commit/10879b679e665b318d61594b497672aeba9f773d))

## [0.8.0](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.7.0...behavior_machines/v0.8.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* Circuit::push and Builder::{relu,is_zero,at_least,or,and, mask,none_earlier} return Result<_, Refusal>; Refusal gains Full.

### Bug Fixes

* circuit resumes memory composites at every cursor the engine produces ([b6ab493](https://github.com/seuros/behavior_machines/commit/b6ab493e4eec32176738f49fc4d6bf109ab7363a))

## [0.7.0](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.6.1...behavior_machines/v0.7.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* one Refusal, Duration time, sealed Ruby values, matryona 0.5

### Features

* one Refusal, Duration time, sealed Ruby values, matryona 0.5 ([3a77a4d](https://github.com/seuros/behavior_machines/commit/3a77a4da156d17e74622bf85686efded2425ca69))

## [0.6.1](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.6.0...behavior_machines/v0.6.1) (2026-11-06)


### Bug Fixes

* keep test modules out of the packaged crate ([ee78272](https://github.com/seuros/behavior_machines/commit/ee782724950de2d9268731e04ca322889e24fbdd))
* share circuit test fixtures between effectful and parity tests ([3ec6d33](https://github.com/seuros/behavior_machines/commit/3ec6d3301f23cc5f39df71bedd2bc764db2cfa44))

## [0.6.0](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.5.0...behavior_machines/v0.6.0) (2026-11-02)


### ⚠ BREAKING CHANGES

* **circuit:** trees, statuses and times come from behavior-machines 0.3; a Node built with behavior-machines 0.2 is a different type.
* the state-machines feature needs state-machines 0.34; a machine built with 0.32 or 0.33 no longer drives the machine leaves.

### Bug Fixes

* **circuit:** lower trees from behavior-machines 0.3 ([5f8d8ee](https://github.com/seuros/behavior_machines/commit/5f8d8eefaa6884250a14ecbaa72d8c26361f724a))
* follow state-machines 0.34 with a caret ([369cf39](https://github.com/seuros/behavior_machines/commit/369cf39fa8ed5952c6332f038b93874bfe61b14d))

## [0.5.0](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.4.0...behavior_machines/v0.5.0) (2026-11-01)


### Features

* verify release gem checksums before pushing ([9728089](https://github.com/seuros/behavior_machines/commit/9728089643b74dababadc3caca62c2ffc8f23b0b))


### Bug Fixes

* enable the rb-sys compiled fallback so new Rubies can build ([f0f298f](https://github.com/seuros/behavior_machines/commit/f0f298f62cbae6014a1fc0218d7d9b7ce8f78661))

## [0.4.0](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.3.1...behavior_machines/v0.4.0) (2026-11-01)


### Features

* share the family clock and honour an ambient deadline ([7bb7ca3](https://github.com/seuros/behavior_machines/commit/7bb7ca3502315c9e516b9906adab7e1f6bace02e))


### Bug Fixes

* a failed gem push fails the release ([0d79c5c](https://github.com/seuros/behavior_machines/commit/0d79c5ce7f85df4b3848187e710cd5f5c20744ea))
* a lone checkout can bundle ([bd8b6a0](https://github.com/seuros/behavior_machines/commit/bd8b6a09f5716505ea6d6cff6cbed045fc212477))
* **native:** compare status Symbols by identity ([6555ab1](https://github.com/seuros/behavior_machines/commit/6555ab1972493ea8735080bcf1856f4ff97a22ca))
* state_machines is a development dependency ([6b64ebd](https://github.com/seuros/behavior_machines/commit/6b64ebdbf87eb80387869a30a2921bd43b93ff4d))

## [0.3.1](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.3.0...behavior_machines/v0.3.1) (2026-10-29)


### Bug Fixes

* **circuit:** reject cursor state from another tree; drop dead halt ops ([6a445b1](https://github.com/seuros/behavior_machines/commit/6a445b1635c736e245a653591fbc3af895613ed5))

## [0.3.0](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.2.0...behavior_machines/v0.3.0) (2026-10-28)


### Features

* add behavior-machines-circuit crate ([d066365](https://github.com/seuros/behavior_machines/commit/d066365048972d49ab41a09d668e62e3b9aaa407))
* **circuit:** stage effectful actions with explicit cancellation ([e207c2e](https://github.com/seuros/behavior_machines/commit/e207c2e880fb858a02dd9b0270af9ae8d033a239))

## [0.2.0](https://github.com/seuros/behavior_machines/compare/behavior_machines/v0.1.0...behavior_machines/v0.2.0) (2026-10-14)


### Features

* **core:** add Node::map ([312f66e](https://github.com/seuros/behavior_machines/commit/312f66eaca4c23c932282a7021cbd2ced7921c6a))


### Bug Fixes

* report looping decorators as due between runs ([bff0490](https://github.com/seuros/behavior_machines/commit/bff04905ef15c6fa4e57be80d4dcefb665426e8f))

## 0.1.0 (2026-10-14)


### Features

* extract behavior-machines ([7b6a757](https://github.com/seuros/behavior_machines/commit/7b6a757291f35f18e6787aface97b5be68e4e410))
