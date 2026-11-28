### iOS Setup

#### iOS background audio

To continue playback or receive remote commands in the background, add the `audio` background mode to your iOS project's `ios/Runner/Info.plist`:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>audio</string>
</array>
```
