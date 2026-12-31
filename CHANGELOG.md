# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Breaking Changes

- Precompiled Linux gems (`x86_64-linux`, `aarch64-linux`) now require **glibc >= 2.34** (previously `2.29`) because `rake-compiler-dock` `1.13.0` builds on Ubuntu 22.04. On older systems such as Debian 11 or Ubuntu 20.04, install from source with `gem install nokolexbor --platform=ruby`. ([#56](https://github.com/serpapi/nokolexbor/pull/56))
- `NodeSet#push`, `#<<`, `#include?`, and `#delete` now raise `ArgumentError` (`"node must be a Nokolexbor::Node"`) for non-node arguments to match Nokogiri, instead of raising `TypeError` or misbehaving / segfaulting on `XPathContext` arguments. ([#56](https://github.com/serpapi/nokolexbor/pull/56), [#59](https://github.com/serpapi/nokolexbor/pull/59))
- `XPathContext.new` now raises `TypeError` for non-node `T_DATA` arguments (such as `XPathContext` or `NodeSet`) instead of unwrapping an incompatible pointer. ([#56](https://github.com/serpapi/nokolexbor/pull/56), [#59](https://github.com/serpapi/nokolexbor/pull/59))

### Added

- Support Ruby `4.1` by migrating `Nokolexbor::Node` and `Nokolexbor::XPathContext` from the removed untyped `Data_Wrap_Struct` / `Data_Get_Struct` macros to `TypedData`, and ship precompiled native gems for Ruby `4.1`. ([#56](https://github.com/serpapi/nokolexbor/pull/56), fixes [#57](https://github.com/serpapi/nokolexbor/issues/57))
- Add `Node#unwrap_cdata_text` to strip a single complete legacy CDATA guard from text content without mutating the node. ([#39](https://github.com/serpapi/nokolexbor/pull/39))

### Changed

- Cache right-to-left selector entry chains and evaluate tokens inside each compound selector left-to-right in Lexbor's `:is()`, `:not()`, and `:current()` matcher, fixing the `v0.8.0` performance regression on selectors combining cheap filters with `:has()`. ([#56](https://github.com/serpapi/nokolexbor/pull/56))

### Fixed

- Skip broken `cmake` executables on `PATH` (such as MSYS2's `cmake` on Windows Ruby 3.1) when building Lexbor from source. ([#60](https://github.com/serpapi/nokolexbor/pull/60))

## [0.8.0] - 2026-07-24

### Added

- Support `Node#pointer_id`, `Node#eql?`, and `Node#hash` for node identity comparisons and `Hash`/`Set` grouping. ([#24](https://github.com/serpapi/nokolexbor/pull/24))

### Fixed

- Fix `<template>` `inner_html` serialization raising `Nokolexbor::Lexbor::Error`. ([#30](https://github.com/serpapi/nokolexbor/issues/30))
- Fix `inner_html=` dropping table elements (`<tr>`, `<td>`, etc.) when parsing HTML fragments. ([#33](https://github.com/serpapi/nokolexbor/issues/33))
- Fix segmentation fault when replacing a node's content while iterating a `NodeSet`. ([#34](https://github.com/serpapi/nokolexbor/issues/34))
- Fix `~` and `+` sibling combinators (with backtracking) inside `:not()`, `:is()`, and `:current()` pseudo-class functions. ([#29](https://github.com/serpapi/nokolexbor/pull/29))
- Fix crash (SIGSEGV) when XPath axis traversal starts from attribute nodes. ([#28](https://github.com/serpapi/nokolexbor/pull/28))

## [0.7.0] - 2026-03-25

### Breaking Changes

- Drop precompiled native gem support for Ruby `2.7` and Ruby `3.0`.

### Added

- Support `Nokolexbor::HTML5::Builder` DSL (including `#to_html` and `#to_s`).
- Add Ruby `4.0` support and precompiled native gems. ([#21](https://github.com/serpapi/nokolexbor/pull/21))

### Fixed

- Fix Ruby `4.0` compiler warnings. ([#21](https://github.com/serpapi/nokolexbor/pull/21))

## [0.6.4] - 2026-03-22

### Breaking Changes

- Drop cross-compilation for Ruby `2.6`.

### Added

- Support passing a `Node` as the document argument when creating nodes, and allow passing `nil` to `NodeSet.new`. ([#19](https://github.com/serpapi/nokolexbor/issues/19))

### Fixed

- Fix a thread-safety race condition in CSS parser and selector allocation by caching parsers per thread. ([#20](https://github.com/serpapi/nokolexbor/pull/20))

## [0.6.2] - 2025-05-13

- Patch version bump for gem release.

## [0.6.1] - 2025-05-13

### Added

- Automatically encode input strings to UTF-8 when necessary during HTML parsing.

### Fixed

- Fix Lexbor build compatibility with CMake `>= 4.0`.

## [0.6.0] - 2024-12-31

### Breaking Changes

- Precompiled Linux gems increased the minimum supported glibc version from `2.17` to `2.29`.

### Added

- Precompiled native gems for Ruby `3.4`.
- Support TruffleRuby.

### Changed

- Optimize `#at_css` and `#css` initialization performance. ([#14](https://github.com/serpapi/nokolexbor/pull/14))

### Fixed

- Fix HTML parser memory leak.
- Fix `#nokogiri_css` and `#nokogiri_at_css` compatibility with Nokogiri `>= 1.17.0`.
- Fix compilation errors on stricter C compilers.

For earlier releases (`0.2.0` through `0.5.4`), see the [git tags](https://github.com/serpapi/nokolexbor/tags).

[Unreleased]: https://github.com/serpapi/nokolexbor/compare/v0.8.0...HEAD
[0.8.0]: https://github.com/serpapi/nokolexbor/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/serpapi/nokolexbor/compare/v0.6.4...v0.7.0
[0.6.4]: https://github.com/serpapi/nokolexbor/compare/v0.6.2...v0.6.4
[0.6.2]: https://github.com/serpapi/nokolexbor/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/serpapi/nokolexbor/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/serpapi/nokolexbor/compare/v0.5.4...v0.6.0
