# Changelog

## [0.3.1](https://github.com/unified-systems-com/gitlab-tap/compare/v0.3.0...v0.3.1) (2027-01-02)


### Bug Fixes

* require tap 0.10.0 ([4002659](https://github.com/unified-systems-com/gitlab-tap/commit/4002659d0f52801083074adec680b4f9cd79e813))
* require tap 0.10.0 ([7d6c467](https://github.com/unified-systems-com/gitlab-tap/commit/7d6c467334c3e4ecfd42e093e06a43b3a37deeab))

## [0.3.0](https://github.com/unified-systems-com/gitlab-tap/compare/v0.2.1...v0.3.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* needs tap 0.10.0-rc.1 or later and a fresh grid.

### Bug Fixes

* run on tap 0.10 ([69f2cb5](https://github.com/unified-systems-com/gitlab-tap/commit/69f2cb51f7cdd6527cd38ecf70de8eb7c044978b))


### Documentation

* **spec:** state the aws_core floor as 0.12.1 ([ca6c055](https://github.com/unified-systems-com/gitlab-tap/commit/ca6c055bdafdaa07e80f9fe807da9e6dee97b5aa))

## [0.2.1](https://github.com/unified-systems-com/gitlab-tap/compare/v0.2.0...v0.2.1) (2026-12-08)


### Bug Fixes

* raise the tap floor to v0.7.1, identity_core 0.2.1, aws_core 0.10.5 (tap[#1760](https://github.com/unified-systems-com/gitlab-tap/issues/1760)) ([366e8fc](https://github.com/unified-systems-com/gitlab-tap/commit/366e8fcac459b7f2d8d59560324b2eb9ed6d3023))
* raise the tap floor to v0.7.1, identity_core 0.2.1, aws_core 0.10.5 (tap[#1760](https://github.com/unified-systems-com/gitlab-tap/issues/1760)) ([125faa3](https://github.com/unified-systems-com/gitlab-tap/commit/125faa3b2286c64e129f882bf0dde543a8c3185a))

## [0.2.0](https://github.com/unified-systems-com/gitlab-tap/compare/v0.1.3...v0.2.0) (2026-12-03)


### ⚠ BREAKING CHANGES

* requires tap 0.6.4, identity_core 0.2.0 and aws_core 0.10.3. The pre-0.6 migration chain is replaced by 0001_baseline, so a database migrated on the old chain must be reloaded.
* move onto tap v0.6.4: floor, workflow pins, dependency pins

### Features

* move onto tap v0.6.4: floor, workflow pins, dependency pins ([ee3d600](https://github.com/unified-systems-com/gitlab-tap/commit/ee3d6009437ed94ebc76e84632d91e3be7b61e52))
* reset the schema to one 0001_baseline generated against tap v0.6.4 ([70be3b2](https://github.com/unified-systems-com/gitlab-tap/commit/70be3b2ae8aa1a5bb591eca12c8ee12ad6787fc0))

## [0.1.3](https://github.com/unified-systems-com/gitlab-tap/compare/v0.1.2...v0.1.3) (2026-11-25)


### Bug Fixes

* ship the history event-time migration on the tap v0.5.0 floor ([ac66ae0](https://github.com/unified-systems-com/gitlab-tap/commit/ac66ae0bdd8e082e40ba99315fe7f94b33847044))
* ship the history event-time migration on the tap v0.5.0 floor ([3d99d66](https://github.com/unified-systems-com/gitlab-tap/commit/3d99d66de9925918b8c85bb9acf30d0d4bca30c7))

## [0.1.2](https://github.com/unified-systems-com/gitlab-tap/compare/v0.1.1...v0.1.2) (2026-11-24)


### Features

* declare event time for every model (tap v0.4.7) ([b730ce7](https://github.com/unified-systems-com/gitlab-tap/commit/b730ce75a62951e870a6756ee65bf40936167ea7))
* declare event time for every model (tap v0.4.7) ([04bfa3d](https://github.com/unified-systems-com/gitlab-tap/commit/04bfa3d03f38d12e5631dd7ee01f5e31b020b3b3))
* tap v0.4.9 — spine copies migration, format "1" documents ([f687556](https://github.com/unified-systems-com/gitlab-tap/commit/f6875560efcab9f222a1f40abfbc0b8f1e77bd39))
* tap v0.4.9 — spine copies migration, format "1" documents ([3fecd97](https://github.com/unified-systems-com/gitlab-tap/commit/3fecd97d0423ac1a8441f0061c812e37599d26ed))

## [0.1.1](https://github.com/unified-systems-com/gitlab-tap/compare/v0.1.0...v0.1.1) (2026-11-17)


### Features

* declare Dimension nodes for this plugin's dimension keys ([#32](https://github.com/unified-systems-com/gitlab-tap/issues/32)) ([f236a28](https://github.com/unified-systems-com/gitlab-tap/commit/f236a2831c488a939c2767e4b0d651c9ec4ccbe0))


### Bug Fixes

* read dimensions by name on either storage shape; pin identity_core v0.1.7 ([69a6b3c](https://github.com/unified-systems-com/gitlab-tap/commit/69a6b3cd7f89c2fb41824190cd9648c543552225))
* read dimensions by name on either storage shape; pin identity_core v0.1.7 ([817f3cb](https://github.com/unified-systems-com/gitlab-tap/commit/817f3cb17d4f2a224a37fc5b923c9120773b1261))
