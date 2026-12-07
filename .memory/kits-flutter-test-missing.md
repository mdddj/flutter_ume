---
name: kits-flutter-test-missing
description: Only channel_monitor has tests, and its pubspec was missing the flutter_test dev dependency
type: fact
---

## Why

`kits/flutter_ume_kit_channel_monitor/test/flutter_ume_kit_channel_monitor_test.dart` exists
but `flutter test` refused to run it: the pubspec listed only `flutter_lints` in
dev_dependencies. Fixed on 2026-12 with `flutter_test: sdk: flutter`.

The test file currently contains no `test()` bodies, so `flutter test` prints
"No tests ran" — that still proves the file compiles.

## How to apply

Any new kit test needs `flutter_test` under dev_dependencies; a `flutter test` that fails
with "cannot run without a dependency on package:flutter_test" means the dep is missing,
not that tests are broken.

Related: [[verify-kits-against-local-core]]
