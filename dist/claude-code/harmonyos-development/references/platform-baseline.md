# Platform Baseline

## Default policy

- Default for new production projects: HarmonyOS 7 / API 26.0.0 Release. The [official version table](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-allversion/) lists 26.0.1 Release (2026-11-30) for projects that need its additions, not as a required upgrade.
- Existing API 24 Release projects remain valid; preserve their configured baseline unless migration is requested.
- New apps should use the Stage model.
- FA model is legacy and should only appear in migration explanations.

## Answering rules

1. Inspect the project SDK settings first. For a new project without settings, use API 26.0.0 Release as the toolchain baseline.
2. Choose `compatibleSdkVersion` from the intended device coverage; compiling with API 26 does not require a minimum device API of 26.
3. Keep `compatibleSdkVersion <= targetSdkVersion <= compileSdkVersion`. Review behavior changes before increasing the target; guard newer calls and provide fallbacks for older devices.
4. For debugging, request or inspect:
   - DevEco Studio version
   - compileSdkVersion
   - compatibleSdkVersion / targetSdkVersion
   - module.json5
   - oh-package.json5
   - full build error log

## Toolchain notes

- API 24 projects must not receive unguarded API 26-only calls.
- API 26 Release toolchain: DevEco Studio / Command Line Tools 26.0.0.821, SDK 26.0.0 Release, Hvigor 6.26.4, ohpm 26.0.0.630, Node.js 24.14.1, Emulator 26.0.0.400, hstack 6.1.0.
- The .821 pairing above is the original one. The [26.0.0 overview](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-2600/) also lists Windows/macOS IDE patches 26.0.0.851 and 26.0.0.865; neither supplies the 26.0.1 APIs.
- For a feature that requires SDK 26.0.1 Release, use the [matched 26.0.1 tools](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/deveco-studio-new-features-2601): Windows/macOS DevEco Studio and command-line tools 26.0.1.450, Hvigor 6.26.22, ohpm 26.0.1.220, Node.js 24.14.1. Raising compile SDK does not require raising the minimum. See `navigation.md` for a mixed-version example.
- Pin `targetSdkVersion` explicitly during an IDE upgrade: if omitted, it may move to the bundled SDK version and enable new target-dependent behavior.

Sources: [Upgrade guide](https://developer.huawei.com/consumer/en/doc/harmonyos-releases/upgrade-adaptation), [toolchain pairing](https://developer.huawei.com/consumer/en/doc/harmonyos-releases/deveco-studio-new-features-2600).
