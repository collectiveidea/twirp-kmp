# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

 * Update dependencies. See [#35](https://github.com/collectiveidea/twirp-kmp/pull/35).
   * Bump Kotlin to [2.5.0](https://kotlinlang.org/docs/whatsnew25.html)
   * Runtime - Bump Ktor to [3.6.3](https://github.com/ktorio/ktor/releases/tag/3.6.3)
   * Bump AGP to [9.5.3](https://developer.android.com/build/releases/agp-9-5-0-release-notes)
   * Bump Gradle to [9.9.4](https://docs.gradle.org/9.9.4/release-notes.html)
   * Bump ktlint to [2.0.0](https://github.com/ktlint/ktlint/releases/tag/2.0.0)
   * kotlinx-serialization and pbandk were already on their latest releases, [1.13.0](https://github.com/Kotlin/kotlinx.serialization/releases/tag/v1.13.0) and [0.16.0](https://github.com/streem/pbandk/releases/tag/v0.16.0).
 * Compile with Kotlin's [unused return value checker](https://kotlinlang.org/docs/unused-return-value-checker.html) in full mode. Kotlin can now warn when a caller ignores a value that the runtime returns. See [#35](https://github.com/collectiveidea/twirp-kmp/pull/35).

## [1.1.1] - 2026-11-20

 * Generator - Lowercase generated method names the same way in every locale, so e.g. an `Index` RPC no longer generates `ındex` under a Turkish default locale. See [#31](https://github.com/collectiveidea/twirp-kmp/pull/31).
 * Update dependencies. See [#30](https://github.com/collectiveidea/twirp-kmp/pull/30).
   * Bump Kotlin to [2.4.21](https://kotlinlang.org/docs/whatsnew2420.html)
   * Runtime - Bump kotlinx-serialization to [1.13.0](https://github.com/Kotlin/kotlinx.serialization/releases/tag/v1.13.0)
   * Runtime - Bump Ktor to [3.6.1](https://github.com/ktorio/ktor/releases/tag/3.6.1)
   * Bump AGP to [9.5.2](https://developer.android.com/build/releases/agp-9-5-0-release-notes)
   * Bump Gradle to [9.9.2](https://docs.gradle.org/9.9.2/release-notes.html)
   * pbandk was already on its latest release, [0.16.0](https://github.com/streem/pbandk/releases/tag/v0.16.0).

## [1.1.0] - 2026-07-20

 * Update dependencies and migrate to AGP 9 / Gradle 9. See [#26](https://github.com/collectiveidea/twirp-kmp/pull/26).
   * Bump Kotlin to [2.4.10](https://kotlinlang.org/docs/whatsnew24.html)
   * Runtime - Bump kotlinx-serialization to [1.11.0](https://github.com/Kotlin/kotlinx.serialization/releases/tag/v1.11.0)
   * Runtime - Bump Ktor to [3.5.1](https://github.com/ktorio/ktor/releases/tag/3.5.1)
   * Migrate to AGP [9.3.0](https://developer.android.com/build/releases/agp-9-3-0-release-notes) and Gradle [9.6.1](https://docs.gradle.org/9.6.1/release-notes.html)
   * pbandk was already on its latest release, [0.16.0](https://github.com/streem/pbandk/releases/tag/v0.16.0).
   * **BREAKING** Runtime - Now publishes Java 11 bytecode (was Java 8); build against it with a JDK 11+ toolchain.
   * **BREAKING** Runtime - Dropped the deprecated x86_64 Apple targets `macosX64` and `tvosX64`.
 * Bump ktlint to 1.8.0. See [#25](https://github.com/collectiveidea/twirp-kmp/pull/25).

## [1.0.1] - 2025-10-23

 * Update dependencies. See [#22](https://github.com/collectiveidea/twirp-kmp/pull/22).
   * Bump Kotlin to 2.2.20
   * Bump gradle to 8.14.3
   * Runtime - Bump Ktor to 3.3.1
   * Runtime - Bump kotlinx-serialization to 1.9.0
   * Runtime - Bump Android Gradle Plugin to 8.13 

## [1.0.0] - 2024-11-26

 * Runtime - Refactor and cleanup `Any?` JSON deserialization. See [#19](https://github.com/collectiveidea/twirp-kmp/pull/19). 
 * Update dependencies. See [#17](https://github.com/collectiveidea/twirp-kmp/pull/17).
    * Bump Kotlin from 2.0.20 to 2.0.21
    * Runtime - Bump Ktor to 3.0.1
    * Runtime - Bump kotlinx-serialization to 1.7.3
    * Bump pbandk to 0.16.0
 * **BREAKING** Rename project from twirp-kmm to twirp-kmp. See [#16](https://github.com/collectiveidea/twirp-kmm/pull/16).
 * Generator - Ensure generator .jar artifact is built for Java 8. See [#15](https://github.com/collectiveidea/twirp-kmm/pull/15).

## [0.4.0] - 2024-09-03

### Added

 * Runtime - Add additional targets (`js`, `jvm`, etc). See [#13](https://github.com/collectiveidea/twirp-kmm/pull/13).

### Changed

 * Runtime - Enabled Explicit API mode (see [#11](https://github.com/collectiveidea/twirp-kmm/pull/11)). This
   might hide some of our internal library helpers from downstream consumers.
 * Update dependencies
   * Bump Kotlin from 1.9.21 to 2.0.20
   * Runtime - Bump kotlinx-serialization dependency from 1.6.0 to 1.7.1
   * Runtime - Bump ktor dependency from 2.3.6 to 2.3.12
   * Runtime - Bump Android Gradle Plugin from 8.1.2 to 8.5.2
   * Runtime - Bump Android Compile SDK to 34
   * Bump PBandK from 0.14.2 to 0.15.0
   * Bump gradle from 8.4 to 8.7

## [0.3.2] - 2023-12-06

### Changed

 * Bump Kotlin version from 1.8.10 to 1.9.21
 * Runtime - Bump kotlinx-serialization dependency from 1.4.1 to 1.6.0
 * Runtime - Bump ktor dependency from 2.2.3 to 2.3.6
 * Runtime - Bump Android Gradle Plugin from 7.4.1 to 8.1.2
 * Runtime - Explicitly target Java 8 compatibility.
 * Bump gradle from 7.5.1 to 8.4

## [0.3.1] - 2023-02-15

### Fixed

 * Generator - Fixed a type issue in generated service code. See [#6](https://github.com/collectiveidea/twirp-kmm/pull/6).

## [0.3.0] - 2023-02-15

### Added

 * Runtime - Added helper method to `ServiceException` for checking `304 Not Modified` server response. See [#5](https://github.com/collectiveidea/twirp-kmm/pull/5).

### Changed

 * Generator - Generated service methods now return a `Pair`, to access response headers. See [#4](https://github.com/collectiveidea/twirp-kmm/pull/4).
 * Generator - `requestHeaders` type changed from `Map<String, String>` to `Header` for consistency with `Pair` result. See [#4](https://github.com/collectiveidea/twirp-kmm/pull/4).

## [0.2.0] - 2023-02-13

### Added

 * Generator - Generated service methods now accept optional request headers. See [#2](https://github.com/collectiveidea/twirp-kmm/pull/2).

## [0.1.0] - 2022-12-05

Initial Release
