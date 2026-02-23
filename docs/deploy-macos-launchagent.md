# Deploy on macOS LaunchAgent

## 1) Create plist

Create `~/Library/LaunchAgents/com.1morebuild.local-whisper-service.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>com.1morebuild.local-whisper-service</string>

    <key>ProgramArguments</key>
    <array>
      <string>/bin/bash</string>
      <string>-lc</string>
      <string>cd /Users/haitianliu/Projects/local-whisper-service && ./run.sh</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <true/>

    <key>StandardOutPath</key>
    <string>/tmp/local-whisper-service.out.log</string>

    <key>StandardErrorPath</key>
    <string>/tmp/local-whisper-service.err.log</string>
  </dict>
</plist>
```

## 2) Load service

```bash
launchctl unload ~/Library/LaunchAgents/com.1morebuild.local-whisper-service.plist 2>/dev/null || true
launchctl load ~/Library/LaunchAgents/com.1morebuild.local-whisper-service.plist
launchctl list | grep local-whisper-service
```

## 3) Verify

```bash
curl http://127.0.0.1:8099/health
```
