### macOS Setup

Standard media controls require no extra setup. For HTTP/HTTPS streams in a sandboxed app, enable outgoing network access in `macos/Runner/*.entitlements`:

```xml
<key>com.apple.security.network.client</key>
<true/>
```
