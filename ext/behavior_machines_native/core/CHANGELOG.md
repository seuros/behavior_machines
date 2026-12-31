# Changelog

## [0.5.1](https://github.com/seuros/behavior_machines/compare/behavior-machines-v0.5.0...behavior-machines-v0.5.1) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([36b98c1](https://github.com/seuros/behavior_machines/commit/36b98c1317ce5ab7a80a7aaed20289930c728965))

## [0.5.0](https://github.com/seuros/behavior_machines/compare/behavior-machines-v0.4.1...behavior-machines-v0.5.0) (2026-11-17)


### ⚠ BREAKING CHANGES

* HeapTree, a growable tree sharing the fixed tree's semantics

### Features

* HeapTree, a growable tree sharing the fixed tree's semantics ([66ec67e](https://github.com/seuros/behavior_machines/commit/66ec67e4f22c0c402e52435ea7e208768326e6fb))

## [0.4.1](https://github.com/seuros/behavior_machines/compare/behavior-machines-v0.4.0...behavior-machines-v0.4.1) (2026-11-16)


### Bug Fixes

* lower deep decorator chains without recursing in post_order ([345fb13](https://github.com/seuros/behavior_machines/commit/345fb138420843714ee77b12363a4c64f3341ecb))

## [0.4.0](https://github.com/seuros/behavior_machines/compare/behavior-machines-v0.3.1...behavior-machines-v0.4.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* one Refusal, Duration time, sealed Ruby values, matryona 0.5

### Features

* one Refusal, Duration time, sealed Ruby values, matryona 0.5 ([3a77a4d](https://github.com/seuros/behavior_machines/commit/3a77a4da156d17e74622bf85686efded2425ca69))

## [0.3.1](https://github.com/seuros/behavior_machines/compare/behavior-machines-v0.3.0...behavior-machines-v0.3.1) (2026-11-06)


### Bug Fixes

* keep test modules out of the packaged crate ([ee78272](https://github.com/seuros/behavior_machines/commit/ee782724950de2d9268731e04ca322889e24fbdd))

## [0.3.0](https://github.com/seuros/behavior_machines/compare/behavior-machines-v0.2.0...behavior-machines-v0.3.0) (2026-11-02)


### ⚠ BREAKING CHANGES

* the state-machines feature needs state-machines 0.34; a machine built with 0.32 or 0.33 no longer drives the machine leaves.

### Bug Fixes

* follow state-machines 0.34 with a caret ([369cf39](https://github.com/seuros/behavior_machines/commit/369cf39fa8ed5952c6332f038b93874bfe61b14d))

## [0.2.0](https://github.com/seuros/behavior_machines/compare/behavior-machines-v0.1.0...behavior-machines-v0.2.0) (2026-10-14)


### Features

* **core:** add Node::map ([312f66e](https://github.com/seuros/behavior_machines/commit/312f66eaca4c23c932282a7021cbd2ced7921c6a))


### Bug Fixes

* report looping decorators as due between runs ([bff0490](https://github.com/seuros/behavior_machines/commit/bff04905ef15c6fa4e57be80d4dcefb665426e8f))

## 0.1.0 (2026-10-14)


### Features

* extract behavior-machines ([7b6a757](https://github.com/seuros/behavior_machines/commit/7b6a757291f35f18e6787aface97b5be68e4e410))
