### Background Keep-Alive

Helps keep audio streaming active when the app is in the background.

#### Method Signature

`FlutterMediaSessionPlatform.instance.setBackgroundKeepAlive(bool enabled)`

| Parameter | Type | Required? | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `enabled` | `bool` | **Yes** | `false` | `true` to acquire the platform keep-alive primitives (wake lock and Wi-Fi lock on Android); `false` to release them. |

```dart
// Acquire the keep-alive primitives during active playback
await FlutterMediaSessionPlatform.instance.setBackgroundKeepAlive(true);

// Release them when playback stops
await FlutterMediaSessionPlatform.instance.setBackgroundKeepAlive(false);
```

#### Platform Behaviors

- **Android:** Acquires `PARTIAL_WAKE_LOCK` and a Wi-Fi lock (`WIFI_MODE_FULL_LOW_LATENCY` on API 29+, `WIFI_MODE_FULL_HIGH_PERF` below). The `android.permission.WAKE_LOCK` permission is already included by the plugin's manifest. Both are released on `deactivate()`.
- **Linux:** Inhibits system screensaver and idle sleep via D-Bus (`org.freedesktop.ScreenSaver` `Inhibit`/`UnInhibit`), released on `deactivate()`.
- **macOS:** Holds an `IOPMAssertion` (`kIOPMAssertionTypePreventUserIdleSystemSleep`) preventing idle system sleep, released on `deactivate()`.
- **Windows:** Calls `SetThreadExecutionState(ES_CONTINUOUS | ES_SYSTEM_REQUIRED)`, released on `deactivate()`.
- **Web:** Requests a screen wake lock via `navigator.wakeLock.request('screen')` to keep the display active (best effort). The browser releases it when the tab is hidden, and it is released on `deactivate()`.
- **iOS:** No-op: background audio is sustained by the OS audio session (`UIBackgroundModes: audio`), and iOS has no public wake/Wi-Fi lock API.
