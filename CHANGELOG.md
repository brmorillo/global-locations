# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [5.0.3](https://github.com/brmorillo/global-locations/compare/v5.0.2...v5.0.3) (2026-12-02)

### Bug Fixes

* **security:** remove the `@brmorillo/utils` runtime dependency. The package now has zero runtime dependencies: the 5 helpers it used are native code, so consumers no longer install axios, the AWS SDK, loggers and their transitive packages (clears Socket "network access" / "filesystem access" supply-chain alerts). Public API unchanged.

## [5.0.2](https://github.com/brmorillo/global-locations/compare/v5.0.1...v5.0.2) (2026-12-02)

### Bug Fixes

* **security:** override axios, follow-redirects and form-data (transitive via @brmorillo/utils) to patched versions
* exclude sourcemaps from the published package ([4208c6a](https://github.com/brmorillo/global-locations/commit/4208c6af2c15b56b17110acd53703a06ec03a71c))

### Build System

* update all dev dependencies to latest (TypeScript kept at 6.0.3: TS 7 is not yet supported by typescript-eslint, ts-jest and tsup dts)
* release pipeline now gates npm publish on quality, security and tarball verification jobs

### Documentation

* enrich README to match the @brmorillo/utils standard ([5a24324](https://github.com/brmorillo/global-locations/commit/5a2432437ab39eedbecc412955902e60c20368ee))

## [5.0.1](https://github.com/brmorillo/global-locations/compare/v5.0.0...v5.0.1) (2026-06-18)


### Bug Fixes

* exclude sourcemaps from the published package ([4208c6a](https://github.com/brmorillo/global-locations/commit/4208c6af2c15b56b17110acd53703a06ec03a71c))


### Documentation

* enrich README to match the @brmorillo/utils standard ([5a24324](https://github.com/brmorillo/global-locations/commit/5a2432437ab39eedbecc412955902e60c20368ee))

## [5.0.0](https://github.com/brmorillo/global-locations/compare/v4.0.3...v5.0.0) (2026-06-17)


### ⚠ BREAKING CHANGES

* **deps:** fixes:
- tsconfig: moduleResolution Node -> bundler (node10 deprecated in TS6)
- tsconfig: add ignoreDeprecations "6.0" (tsup dts injects deprecated baseUrl)
- .prettierrc: endOfLine "auto" (CRLF/LF cross-platform under newer prettier)
- jest: dedicated tsconfig.spec.json with types [jest,node] so TS6 + jest 30
  resolve the test globals (describe/it/expect)

Pipeline fully green: type-check + lint + 68 tests (100% stmt/func/lines,
91.8% branches) + dual CJS/ESM/d.ts build.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

* **deps:** upgrade all dependencies to latest, including majors ([dc8b4d8](https://github.com/brmorillo/global-locations/commit/dc8b4d84e225a5fe78731ef280e5bea907be96f4))

### [4.0.3](https://github.com/brmorillo/global-locations/compare/v4.0.0...v4.0.3) (2025-12-19)


### Bug Fixes

* remove 182 duplicate city entries from US states ([d2218d3](https://github.com/brmorillo/global-locations/commit/d2218d34917f7e00a2bfe9de23a9ed3c047ed9bc))

### [4.0.2](https://github.com/brmorillo/global-locations/compare/v4.0.0...v4.0.2) (2025-12-19)


### Bug Fixes

* remove 182 duplicate city entries from US states ([d2218d3](https://github.com/brmorillo/global-locations/commit/d2218d34917f7e00a2bfe9de23a9ed3c047ed9bc))

### [4.0.1](https://github.com/brmorillo/global-locations/compare/v4.0.0...v4.0.1) (2025-12-19)


### Bug Fixes

* remove 182 duplicate city entries from US states ([d2218d3](https://github.com/brmorillo/global-locations/commit/d2218d34917f7e00a2bfe9de23a9ed3c047ed9bc))

### [3.0.2](https://github.com/brmorillo/global-locations/compare/v3.0.1...v3.0.2) (2025-06-18)

### [3.0.1](https://github.com/brmorillo/global-locations/compare/v3.0.0...v3.0.1) (2025-06-16)

## [3.0.0](https://github.com/brmorillo/global-locations/compare/v2.0.1...v3.0.0) (2025-06-16)


### ⚠ BREAKING CHANGES

* **testes:** Tests for app and standards lib architeture

### Features

* export types ([8377f5f](https://github.com/brmorillo/global-locations/commit/8377f5f21f7e6dd24a8bfbb3ca32965ec62b3770))
* **standard repo:** standard repo ([442cd16](https://github.com/brmorillo/global-locations/commit/442cd16cbbe3d7e0ad4ba00ae3453da00a87b840))


### Bug Fixes

* export ([6cd88c7](https://github.com/brmorillo/global-locations/commit/6cd88c7aae2ecc03ae689761d6170ca0b48bb800))
* findCountryByProperty ([5829d3c](https://github.com/brmorillo/global-locations/commit/5829d3ce401b8ef50fe65eeb5b0deeed3347ced2))


### Documentation

* **comments:** comments in english ([8cdf8ab](https://github.com/brmorillo/global-locations/commit/8cdf8ab8bbb3be0a8265db56c80b16182c3f8e63))


* **testes:** create testes for lib ([d6ff38a](https://github.com/brmorillo/global-locations/commit/d6ff38a61981bb2feab15c5e60208199f2543723))

## [2.0.3](https://github.com/brmorillo/util/compare/v2.0.2...v2.0.3) (2025-01-14)


### Features

* export types ([8377f5f](https://github.com/brmorillo/util/commit/8377f5f21f7e6dd24a8bfbb3ca32965ec62b3770))



## [2.0.2](https://github.com/brmorillo/util/compare/v2.0.1...v2.0.2) (2025-01-14)


### Bug Fixes

* export ([6cd88c7](https://github.com/brmorillo/util/commit/6cd88c7aae2ecc03ae689761d6170ca0b48bb800))
* findCountryByProperty ([5829d3c](https://github.com/brmorillo/util/commit/5829d3ce401b8ef50fe65eeb5b0deeed3347ced2))



## [2.0.1](https://github.com/brmorillo/util/compare/v1.1.0...v2.0.1) (2025-01-14)


### Bug Fixes

* commonjs support ([1761492](https://github.com/brmorillo/util/commit/1761492f3bf0621847b4cf29f366a11f60b22724))
* exports ([228243b](https://github.com/brmorillo/util/commit/228243be821861a27cab0e4e48c58531fd02f163))
* json ([6b23084](https://github.com/brmorillo/util/commit/6b2308456d9155a488b8fba254d597044195f220))
* readme ([c072401](https://github.com/brmorillo/util/commit/c072401e2b2ba85abf8dc1ede6196a842dbc95e4))
* tsconfig ([9c7abff](https://github.com/brmorillo/util/commit/9c7abff72361c4c726517df409ab5510b4c10254))
* tsconfig ([c1f6378](https://github.com/brmorillo/util/commit/c1f637821a141cbe5c4d4282091db6f57ed9fe4a))
* tsconfig for jest ([e45e886](https://github.com/brmorillo/util/commit/e45e8868ee904fb06005933c0a8251e270218b81))


### Features

* Alabama and Alaska Cities ([8516ab0](https://github.com/brmorillo/util/commit/8516ab030f03b4608eaf7b113a5510dad780f578))
* base of countries ([e646ab5](https://github.com/brmorillo/util/commit/e646ab5979e5c0db459f084aefa1583cbacc6205))
* changelog ([9998523](https://github.com/brmorillo/util/commit/9998523dabc588b34433d1e9aa8b55be8993806c))
* countries interface ([de422d4](https://github.com/brmorillo/util/commit/de422d400a8b4b33075fd014c46d0e7900a6856d))
* countries json ([6cdeec7](https://github.com/brmorillo/util/commit/6cdeec7bcb6dd41159b0a407791ec49c039c18e0))
* countries service ([bd9b10e](https://github.com/brmorillo/util/commit/bd9b10ed8c458695d54329d3a99ca6379621f229))
* countries services ([b81d116](https://github.com/brmorillo/util/commit/b81d116777e4e74a7d36b12d26e729a24a4cdf0a))
* EUA States ([67916c2](https://github.com/brmorillo/util/commit/67916c2b2db3f14977039385e5aa3483bc970c5a))
* project ([0972a1c](https://github.com/brmorillo/util/commit/0972a1c31a7893cc8c1699b1627ff33fe2278a80))
* support to commonJS ([f40f539](https://github.com/brmorillo/util/commit/f40f539a7cd0e4e85f38208599acd87242cbc0a8))
* tests ([a2829fc](https://github.com/brmorillo/util/commit/a2829fc4e8aa3c1849afe19bf6589d2acefed7eb))
