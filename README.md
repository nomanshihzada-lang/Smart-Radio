# Smart Radio

Version 1.0.3. Developed by All Technology Update.

Pakistan radio channels: 162 working streams, grouped by city, fully TalkBack-accessible English interface.

- `channels.txt` — channel list (name|city|stream URL). The app loads this file from GitHub and falls back to its bundled list.
- `version.json` — update information. The app checks this file; when a newer versionCode is published, it offers Download update inside the app, downloads the APK from the Release asset in `downloadUrl`, announces percent progress, and opens the installer.
- APK releases are published as GitHub Release assets (tag like `v1.0.3`, asset `SmartRadio-v1.0.3.apk`).
