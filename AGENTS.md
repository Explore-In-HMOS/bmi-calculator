# BMI Calculator

Smart watch BMI calculator: pick weight (30 to 200 kg) and height (100 to 250 cm) in `TextPicker` dialogs, calculate, and see the value on a `Gauge` with its category and a short message. Every calculation is stored in a local relational database and listed on a history page. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder (`TabPage`, `HistoryPage`) |
| SDK | HarmonyOS 5.0.0(12), compatible (`build-profile.json5`, no `targetSdkVersion`) |
| Kits | ArkUI (`Gauge`, `TextPicker`, `ArcList`), ArkData (`relationalStore`), Sensor Service Kit (`vibrator`), Ability Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.VIBRATE` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Home: gender toggle, weight and height rows, Calculate (computes, stores, opens `TabPage`), History; owns the `NavPathStack` (`@Provide('NavPathStack')`) |
| `entry/src/main/ets/pages/TabPage.ets` | Result: `Gauge` 10 to 50, category and message by BMI range |
| `entry/src/main/ets/pages/HistoryPage.ets` | Past records in an `ArcList`, colored by category |
| `entry/src/main/ets/utils/DBManager.ets` | Singleton over `relationalStore`: `bmi.db`, table `bmi_records` (`id`, `weight`, `height`, `bmi`, `date`) |
| `entry/src/main/ets/components/CustomValuePickerDialog.ets` | `TextPicker` custom dialog used for weight and height |
| `entry/src/main/ets/components/CheckBox.ets`, `Header.ets` | Gender selector and header |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Calls `DBManager.getInstance().init` before the page loads |

## Calculation

- `bmi = weight / (height / 100)^2`, rounded to one decimal, in `Index.ets`.
- Categories (`TabPage`, `HistoryPage`): below 18.5 underweight, below 25 normal, below 30 overweight, below 35 obese class 1, otherwise obese class 2. Keep both files in sync when changing thresholds.
- The gender selection only changes the UI and haptics; it is not part of the formula.
- `TabPage` reads its parameter with `getParamByName` and the `tab` string resource (`TabPage`); renaming the route means updating that string too.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator; haptics need a real device. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
