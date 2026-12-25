## 0.5.1
### Fixed
* `SliverValueLayoutBuilder` is laid out again when only the `precedingScrollExtent` or the `userScrollDirection` of its constraints changes. For example, a `SliverFillRemaining` inside it kept its previous size when a sliver before it changed its scroll extent.

### Changed
* New README.

## 0.5.0
### Changed
* Flutter constraints

### Fixed
* Fixes [Flutter 3.32 breaking changes](https://github.com/letsar/value_layout_builder/issues/6)

## 0.4.0
### Changed
* Flutter & Dart SDK constraints
* Removed usage of hashValues (https://github.com/letsar/value_layout_builder/pull/5)

## 0.3.1
### Changed
* Small formatting issues.

## 0.3.0
### Changed
* Add support for null-safety.
* Increase the minimum version of Flutter.
* Increase the minimum version of dart sdk.

## 0.2.0
### Changed
* The minimum version of Flutter.

## 0.1.0
* Initial Open Source release.