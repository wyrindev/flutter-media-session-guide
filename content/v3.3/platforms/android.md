### Android Setup

For standard playback, the plugin registers the media service and handles the Android notification permission request during activation.

#### Android Auto (Optional)

To opt in, add this entry inside your app's `<application>` in `android/app/src/main/AndroidManifest.xml`:

```xml
<meta-data
    android:name="com.google.android.gms.car.application"
    android:resource="@xml/automotive_app_desc" />
```

Create `android/app/src/main/res/xml/automotive_app_desc.xml`:

```xml
<automotiveApp>
    <uses name="media" />
</automotiveApp>
```

These entries declare media support, and this media browser integration requires no Android Auto-specific runtime permission. The plugin supplies the media service through manifest merging. Keep the Android Auto declaration in the apps that opt in.

Call `setMediaLibrary(getChildren: ...)` to expose browsable items and handle `playFromMediaId` and `playFromSearch` in your app. Optionally call `setResumptionItem` to save the item and current position while paused or stopped.

Apps without a media library or a saved resumption item retain the v3.2.1 initial state after `activate()`: a paused session with a placeholder item. With either feature enabled, the playlist stays empty until the app sends metadata or playback state, allowing system controls to request resumption. Enabling the library or setting a resumption item after activation also updates the state if playback data has yet to arrive.

For optional cold start with a shared Flutter engine, see the [plugin usage guide](https://github.com/wyrindev/flutter-media-session/blob/main/doc/usage.md#when-the-app-is-closed-cold-start). See [Android's media app declaration](https://developer.android.com/training/cars/media/auto) for the platform requirements.
#### Stripping Connected Device Permission (Optional)

By default, the plugin declares `FOREGROUND_SERVICE_CONNECTED_DEVICE` for cast/remote device control. If you choose to remove this permission, Android 14+ requires explicitly specifying the foreground service type in `AndroidManifest.xml`:

```xml
<!-- android/app/src/main/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission
        android:name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE"
        tools:node="remove" />

    <application ...>
        <service
            android:name="dev.wyrin.flutter_media_session.FlutterMediaSessionService"
            android:foregroundServiceType="mediaPlayback"
            tools:replace="android:foregroundServiceType" />
    </application>
</manifest>
```
> Custom notification buttons and drawable icons can be configured under **Action Slot Layout**.
