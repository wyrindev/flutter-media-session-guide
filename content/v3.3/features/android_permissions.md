Reduce the permissions declared in your app's merged Android manifest when it does not use casting, connected-device playback, or background keep-alive.

#### Check feature usage

- Check your player, casting plugins, and other dependencies for connected-device foreground services. If the media session never handles casting or connected-device playback, override its service type to `mediaPlayback`.
- Search for `setBackgroundKeepAlive(true)`. If this feature is unused, leave it disabled. If disabling it in an existing integration, call `setBackgroundKeepAlive(false)` and remove the code that enables it.
- Inspect the app's **Merged Manifest** in Android Studio. Keep each permission that another service or dependency still needs.

#### Update the manifest

When all three permissions are unused, add these overrides in `android/app/src/main/AndroidManifest.xml`. Keep only the removal entries that apply to your app.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission
        android:name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE"
        tools:node="remove" />
    <uses-permission
        android:name="android.permission.WAKE_LOCK"
        tools:node="remove" />
    <uses-permission
        android:name="android.permission.ACCESS_WIFI_STATE"
        tools:node="remove" />

    <application>
        <service
            android:name="dev.wyrin.flutter_media_session.FlutterMediaSessionService"
            android:foregroundServiceType="mediaPlayback"
            tools:replace="android:foregroundServiceType" />
    </application>
</manifest>
```

On Android 14 and later, a service declaring the `connectedDevice` type needs the corresponding foreground-service permission. Apply the service override whenever you remove `FOREGROUND_SERVICE_CONNECTED_DEVICE`. Rebuild the app and verify the effective service type and the retained permissions in the merged manifest.
