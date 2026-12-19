# Verification and privacy

Get the signed APK from [APNA XI releases](https://github.com/afzalrehman/APNA-XI/releases). Compare it with SHA256SUMS.txt for the same release. On Windows, run this command in your download folder.

```powershell
Get-FileHash .\APNA-XI.apk -Algorithm SHA256
```

Android package `pk.apnaxi.futsal` · APK signing certificate SHA-256

```text
05bf9d83f07c73878769e76539ac155bc89c0e32a1923ffaaa4f70d50928fe74
```

## What is shared

- Offline practice runs locally. The app can remember your preferred name, team kit, match settings, connection preferences and Club session on your device.
- Online play uses PeerJS signalling, STUN discovery and WebRTC. Other participants may learn your network address. A configured TURN provider can relay traffic. Share room codes only with people you trust.
- Match participants can see names, team details, uploaded crests, match state and results. Use artwork you are allowed to share. Microphone audio is sent to connected voice participants when enabled. Other players could record it.
- Club registration sends a username, password and invitation over HTTPS to the Club service. It stores password hashes, session records, team and match data, rankings and unlocks. Club members can see leaderboard names and scores. Guest play is available without registration.
- Use only a trusted host for LAN play. Avoid sending private information over an unencrypted local connection.

## Reporting

Report ordinary bugs in Issues. Keep security details, tokens, passwords, live codes and personal data out of public issues. For a sensitive issue, ask the maintainer for a private contact route without posting the details.
