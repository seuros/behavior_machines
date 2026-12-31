# Changelog

## [0.6.4](https://github.com/seuros/behavior_machines/compare/behavior-machines-circuit-v0.6.3...behavior-machines-circuit-v0.6.4) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([36b98c1](https://github.com/seuros/behavior_machines/commit/36b98c1317ce5ab7a80a7aaed20289930c728965))

## [0.6.3](https://github.com/seuros/behavior_machines/compare/behavior-machines-circuit-v0.6.2...behavior-machines-circuit-v0.6.3) (2026-11-19)


### Performance Improvements

* bound none_earlier's stored terms with block sums past 64 bits ([1785d43](https://github.com/seuros/behavior_machines/commit/1785d437289332a04a472fdb63851d427e900571))
* lower wide composites without per-term re-normalization ([cf4974d](https://github.com/seuros/behavior_machines/commit/cf4974dd375c2accaa77e405ae319fe6b1aa0cb4))

## [0.6.2](https://github.com/seuros/behavior_machines/compare/behavior-machines-circuit-v0.6.1...behavior-machines-circuit-v0.6.2) (2026-11-17)

## [0.6.1](https://github.com/seuros/behavior_machines/compare/behavior-machines-circuit-v0.6.0...behavior-machines-circuit-v0.6.1) (2026-11-16)


### Bug Fixes

* lower deep decorator chains without recursing in post_order ([345fb13](https://github.com/seuros/behavior_machines/commit/345fb138420843714ee77b12363a4c64f3341ecb))

## [0.6.0](https://github.com/seuros/behavior_machines/compare/behavior-machines-circuit-v0.5.0...behavior-machines-circuit-v0.6.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* Circuit::push and Builder::{relu,is_zero,at_least,or,and, mask,none_earlier} return Result<_, Refusal>; Refusal gains Full.

### Bug Fixes

* circuit resumes memory composites at every cursor the engine produces ([b6ab493](https://github.com/seuros/behavior_machines/commit/b6ab493e4eec32176738f49fc4d6bf109ab7363a))

## [0.5.0](https://github.com/seuros/behavior_machines/compare/behavior-machines-circuit-v0.4.1...behavior-machines-circuit-v0.5.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* one Refusal, Duration time, sealed Ruby values, matryona 0.5

### Features

* one Refusal, Duration time, sealed Ruby values, matryona 0.5 ([3a77a4d](https://github.com/seuros/behavior_machines/commit/3a77a4da156d17e74622bf85686efded2425ca69))

## [0.4.1](https://github.com/seuros/behavior_machines/compare/behavior-machines-circuit-v0.4.0...behavior-machines-circuit-v0.4.1) (2026-11-06)


### Bug Fixes

* share circuit test fixtures between effectful and parity tests ([3ec6d33](https://github.com/seuros/behavior_machines/commit/3ec6d3301f23cc5f39df71bedd2bc764db2cfa44))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * behavior-machines bumped from 0.3.0 to 0.3.1

## [0.4.0](https://github.com/seuros/behavior_machines/compare/behavior-machines-circuit-v0.3.1...behavior-machines-circuit-v0.4.0) (2026-11-02)


### ⚠ BREAKING CHANGES

* **circuit:** trees, statuses and times come from behavior-machines 0.3; a Node built with behavior-machines 0.2 is a different type.

### Bug Fixes

* **circuit:** lower trees from behavior-machines 0.3 ([5f8d8ee](https://github.com/seuros/behavior_machines/commit/5f8d8eefaa6884250a14ecbaa72d8c26361f724a))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * behavior-machines bumped from 0.2.0 to 0.3.0

## [0.3.1](https://github.com/seuros/behavior_machines/compare/behavior-machines-circuit-v0.3.0...behavior-machines-circuit-v0.3.1) (2026-10-29)


### Bug Fixes

* **circuit:** reject cursor state from another tree; drop dead halt ops ([6a445b1](https://github.com/seuros/behavior_machines/commit/6a445b1635c736e245a653591fbc3af895613ed5))

## [0.3.0](https://github.com/seuros/behavior_machines/compare/behavior-machines-circuit-v0.1.0...behavior-machines-circuit-v0.3.0) (2026-10-28)


### Features

* add behavior-machines-circuit crate ([d066365](https://github.com/seuros/behavior_machines/commit/d066365048972d49ab41a09d668e62e3b9aaa407))
* **circuit:** stage effectful actions with explicit cancellation ([e207c2e](https://github.com/seuros/behavior_machines/commit/e207c2e880fb858a02dd9b0270af9ae8d033a239))
