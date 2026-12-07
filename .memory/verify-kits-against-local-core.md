---
name: verify-kits-against-local-core
description: How to check kit dependency versions and compile the 9 kits against the local flutter_ume_plus source
type: procedure
---

## Why

Each kit declares `flutter_ume_plus: ">=5.0.0 <6.0.0"` as a **hosted** dependency, so
`flutter analyze` inside a kit validates the kit against the *published* core, not the
working-tree code. Upgrades to the root package are therefore invisible to kit analysis.

## How to apply

1. Version check (all 10 pubspecs at once):
   `pcu --deep` in repo root — `--deep` recurses into `kits/*`.
2. Compile check against local core: temporarily drop a `pubspec_overrides.yaml` in each kit:
   ```yaml
   dependency_overrides:
     flutter_ume_plus:
       path: ../../
   ```
   then `flutter pub get && flutter analyze` in each kit, then delete the overrides file
   (they must not be committed or published).
3. Real end-to-end compile: scratch `flutter create --platforms=web`, add path deps for root +
   all kits plus the same `dependency_overrides`, then `flutter build web`.
4. Root `flutter analyze` already covers `kits/` sources (root `analysis_options.yaml`),
   so it is the cheapest 0-errors gate.

Baseline noise at 5.3.0: 0 errors, ~75 infos/warnings (deprecated `window`,
`withOpacity`, `package:flutter/material.dart` -> `material_ui`).

Related: [[kits-flutter-test-missing]]
