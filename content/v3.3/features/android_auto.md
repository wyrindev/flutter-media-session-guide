### Declare Android Auto media support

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

#### Register a media library and playback handlers

##### Method Signature

`Future<void> setMediaLibrary({MediaLibraryChildrenProvider? getChildren})`

##### Parameters

| Parameter | Type | Required? | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `getChildren` | `Future<List<MediaLibraryItem>> Function(String parentId)?` | No | `null` | Returns the children of the requested parent. Use `MediaLibraryItem.rootId` for top-level entries. Pass `null` to disable browsing. |

Add these callbacks to your existing `setActionHandler` registration.

| Parameter | Type | Required? | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `onPlay` | `VoidCallback?` | No | `null` | Handles a standard Play command. |
| `onPlayFromMediaId` | `void Function(String mediaId, Duration? resumeFrom)?` | No | `null` | Plays the selected item. A non-null `resumeFrom` supplies the saved position. |
| `onPlayFromSearch` | `void Function(String query)?` | No | `null` | Resolves a voice search and plays a matching item. |

```dart
import 'package:flutter_media_session/flutter_media_session.dart';

// In your session startup code:
final session = FlutterMediaSession();

session.setActionHandler(
  onPlay: play,
  onPlayFromMediaId: (mediaId, resumeFrom) {
    playItem(mediaId, from: resumeFrom ?? Duration.zero);
  },
  onPlayFromSearch: playFromSearch,
);

await session.setMediaLibrary(getChildren: libraryChildren);
```

In the handlers, load the chosen item or resolve the voice query using your own playback engine.

#### Allow browsing when the app is closed

For cold start, add this metadata inside `<application>` in your app's manifest:

```xml
<meta-data
    android:name="dev.wyrin.flutter_media_session.background_engine"
    android:value="true" />
```

Use the shared Flutter engine activity:

```kotlin
import dev.wyrin.flutter_media_session.FlutterMediaSessionActivity

class MainActivity : FlutterMediaSessionActivity()
```

If your app needs a `FlutterFragmentActivity`, use `FlutterMediaSessionFragmentActivity` from the same package.

Register your handlers and library on every startup. Activate immediately when the app is opened normally. When `await session.wasStartedInBackground()` returns `true`, defer `session.activate()` until a playback handler is asked to play.

#### Resume playback

##### Method Signature

`Future<void> setResumptionItem(MediaLibraryItem? item, {Duration position = Duration.zero})`

##### Parameters

| Parameter | Type | Required? | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `item` | `MediaLibraryItem?` | Yes | — | Item to resume. Pass `null` to clear the saved item. |
| `position` | `Duration` | No | `Duration.zero` | Position in the saved item where playback resumes. |

When the track changes, pauses, or stops, save its ID and the latest position from your player:

```dart
await session.setResumptionItem(
  MediaLibraryItem(id: currentTrackId, title: currentTrackTitle),
  position: currentPosition,
);
```

Until the app publishes metadata or playback state, system controllers can request resumption from the saved item. Apply the `resumeFrom` position in your item handler. Call `setResumptionItem(null)` to clear the bookmark. If a controller sends Play while the chosen item is already loading, continue the pending load.

[Android Auto media app requirements](https://developer.android.com/training/cars/media/auto)
