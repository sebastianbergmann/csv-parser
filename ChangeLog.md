# ChangeLog

All notable changes are documented in this file using the [Keep a CHANGELOG](https://keepachangelog.com/) principles.

## [2.0.1] - 2026-12-04

### Fixed

* `Type::integer()` now throws an `InvalidIntegerException` for a value that cannot be represented as an integer instead of silently converting it: a value that is not numeric (`abc`, `01abc`, an empty string), a value with a fractional part (`1.1`), or a value outside the range of `int` (`9223372036854775808`, `1e20`)
* `SplFileObject`'s CSV functionality, which is deprecated in PHP 8.6, is no longer used
* `Parser::parse()` now throws a `CannotReadCsvFileException` instead of a `LogicException` when the path is a directory
* The CSV file is now closed when an exception is raised while a line is parsed according to the schema

## [2.0.0] - 2025-05-14

### Removed

* The `Parser::setEscape()` method has been removed as the underlying PHP functionality will be removed
* This library no longer supports PHP 8.3

## [1.0.1] - 2024-07-03

### Changed

* This project now uses PHPStan instead of Psalm for static analysis

## [1.0.0] - 2024-03-10

* Initial release

[2.0.1]: https://github.com/sebastianbergmann/csv-parser/compare/2.0.0...2.0.1
[2.0.0]: https://github.com/sebastianbergmann/csv-parser/compare/1.0.1...2.0.0
[1.0.1]: https://github.com/sebastianbergmann/csv-parser/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/sebastianbergmann/csv-parser/compare/e425f161f5462586c69be237a56441be6d7c2057...1.0.0
