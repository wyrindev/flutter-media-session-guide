### macOS Setup

#### macOS sandboxed network playback

For HTTP/HTTPS streams in a sandboxed app, enable outgoing network access in `macos/Runner/*.entitlements`:

```xml
<key>com.apple.security.network.client</key>
<true/>
```

Skip this setup if your sandboxed app plays local files only.
