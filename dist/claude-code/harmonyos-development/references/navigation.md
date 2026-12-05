# Navigation Reference

Use this reference when the user asks about routing, page stacks, Navigation, NavDestination, NavPathStack, or replacing legacy router patterns.

## Defaults

- Prefer Navigation and NavPathStack for new HarmonyOS NEXT applications.
- Keep route names, parameters, and page registration explicit.
- Mention SDK version assumptions when using newer Navigation behavior.

## Guidance

- Use a single source of truth for the navigation stack when possible.
- Avoid mixing unrelated routing approaches in one page tree.
- Keep page parameters typed and serializable.
- For nested navigation, explain stack ownership and back behavior clearly.

## Optional destination preloading

- **Optional Stage preloading (since 26.0.1):** With compile SDK 26.0.0, use ordinary `NavPathStack.pushPath(info)`; that SDK does not declare `preloadPath`. To opt in, use compileSdkVersion 26.0.1 with its paired tools, keep compatibleSdkVersion unchanged and pin the existing target unless changing it deliberately.
- With the new SDK, guard the speculative `stack.preloadPath(info)` call with `deviceInfo.apiAvailable('26.0.1')` from `@kit.BasicServicesKit`. The promise warms a destination, not the back stack. Handle rejection without navigating. On the actual click, call `stack.pushPath(info)` once with matching route data, whether preload succeeded, failed, or was skipped.
- Test the same flow on 26.0.0 (no preload call) and 26.0.1 (cache hit and rejection). Expect the same destination and parameters, no entry before the tap, and one Back action to return.

Sources: [Navigation API](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation), [ArkTS version guards](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/arkts-api-compatibility-warning-elim/).

## Review checklist

- The navigation stack is owned by the right component or page shell.
- Back navigation is predictable.
- Parameters are typed and validated.
- Destination pages have clear names and lifecycle assumptions.
