### Audio Interruptions

Configures whether the plugin automatically manages OS audio focus changes (e.g. incoming phone calls, navigation prompts).

#### Method Signature

`FlutterMediaSession().setAutoHandleInterruptions(bool enabled, {bool pauseWhenDucked = false})`

| Parameter | Type | Required? | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `enabled` | `bool` | **Yes** | `false` | `true` to let the plugin request focus and automatically handle pause/duck events; `false` to disable. |
| `pauseWhenDucked` | `bool` | No | `false` | For spoken content: pause instead of letting the system lower the volume during a brief interruption (a navigation prompt). Only used where the platform ducks, i.e. with `enabled` on Android. |

```dart
await FlutterMediaSession().setAutoHandleInterruptions(true);
```

> **Usage Note:** If your playback engine already manages audio focus (such as `just_audio` with `AudioSession` or `media_kit`), leave `enabled: false` to prevent conflicting audio focus handlers. Enable this option when your audio engine does not manage audio focus itself.

> **Platform Support:** Audio focus handling is Android-only. `setAutoHandleInterruptions` is a no-op on iOS, macOS, Windows, Linux, and Web.

#### Spoken Content: Pause for Navigation Prompts (Android)

By default a brief interruption that only asks to lower other audio (a navigation prompt, especially in Android Auto) ducks your volume. That suits music, but lowered speech under another voice cannot be followed. Podcast, audiobook and text-to-speech apps can pause instead:

```dart
await FlutterMediaSession().setAutoHandleInterruptions(true, pauseWhenDucked: true);
```

- The focus request is made with `CONTENT_TYPE_SPEECH` and `willPauseWhenDucked`, so the system asks the app to pause instead of ducking it. Focus is kept, and the app is asked to resume when the prompt is over.
- Each `setAutoHandleInterruptions` call sets both options, so pass `pauseWhenDucked` every time; without it, ducking is restored.
- The plugin must be the only component in the app requesting audio focus. If the player requests its own (the default for `audioplayers` and `just_audio`), turn the player's focus handling off, or the system ducks the player's request and this setting has no effect.
- Pauses and resumes caused by an interruption carry `MediaAction.isInterruption`, so an app can tell them from the user pressing pause:

```dart
FlutterMediaSessionPlatform.instance.onMediaAction.listen((action) {
  if (action == MediaAction.play && action.isInterruption) {
    // Back after a call or a prompt: step back a little so nothing is missed.
    player.seek(player.position - const Duration(seconds: 3));
  }
});
```

