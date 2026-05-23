# Android skills catalog

Install skills with [Android CLI](https://developer.android.com/tools/agents/android-cli):

```text
android skills add --skill=<name> --project=.
android skills add --all
```

| Skill ID | Path | When to use |
| -------- | ---- | ----------- |
| `android-cli` | `devtools/android-cli` | SDK, emulator, project create, docs search, skills install |
| `agp-9-upgrade` | `build/agp/agp-9-upgrade` | Migrate Android app to AGP 9 (not KMP) |
| `navigation-3` | `navigation/navigation-3` | Nav 2 → 3, scenes, deep links, multi-backstack |
| `adaptive` | `jetpack-compose/adaptive` | Adaptive UI, MediaQuery, Grid/FlexBox, Nav3 list-detail |
| `migrate-xml-views-to-jetpack-compose` | `jetpack-compose/migration/migrate-xml-views-to-jetpack-compose` | Incremental View → Compose migration |
| `styles` | `jetpack-compose/theming/styles` | Compose Styles API (experimental) |
| `edge-to-edge` | `system/edge-to-edge` | Edge-to-edge, insets, IME, system bars (Compose) |
| `camera1-to-camerax` | `camera/camera1-to-camerax` | Camera1/Camera2 → CameraX |
| `r8-analyzer` | `performance/r8-analyzer` | R8 keep rules, app size optimization |
| `testing-setup` | `testing/testing-setup` | Testing strategy, libraries, screenshot/UI tests |
| `perfetto-trace-analysis` | `profilers/perfetto-trace-analysis` | Perfetto trace debugging |
| `perfetto-sql` | `profilers/perfetto-sql` | Perfetto SQL queries |
| `play-billing-library-version-upgrade` | `play/play-billing-library-version-upgrade` | Play Billing Library upgrades |
| `engage-sdk-integration` | `play/engage-sdk-integration` | Play Engage SDK clusters |
| `verified-email` | `identity/verified-email` | Credential Manager verified email (client) |
| `appfunctions` | `device-ai/appfunctions` | AppFunctions for on-device agents |
| `jetpack-compose-m3` | `wear/jetpack-compose-m3` | Wear OS Compose Material 3 |
| `display-glasses-with-jetpack-compose-glimmer` | `xr/display-glasses-with-jetpack-compose-glimmer` | XR / AI glasses Compose Glimmer UI |

Gradle verification guidance shared by migration skills: [GRADLE_VERIFICATION.md](GRADLE_VERIFICATION.md).
