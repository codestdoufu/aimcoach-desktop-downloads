# Windows Alpha installation FAQ

Read the [AimCoach Desktop Public Alpha License](AIMCOACH-LICENSE.txt) before downloading the [Windows Alpha prerelease](https://github.com/codestdoufu/aimcoach-desktop-downloads/releases/tag/v0.1.0-alpha.6-owner-preview).

**How do I start?** Extract the entire ZIP to a writable folder and run `AimCoach.exe` from that folder. The ZIP is portable and includes the runtime resources. Local practice requires no account, network connection, Godot or Python installation.

**How do I save a practice?** On Results, choose **Save practice** to write a JSON recording and a CSV summary. **Saved** reopens your original recording read-only, and **Saved files** opens its folder. The default location is `%APPDATA%\Godot\app_userdata\AimCoach\sessions`.

**How do I free the mouse?** Esc stops a running practice and releases the pointer. **Settings & controls** explains the other keys.

**Does saving send my data anywhere?** Records stay on the computer and are never automatically uploaded by Desktop. You can separately choose to open a single-session JSON in the Web analyzer. Benchmark v6 and Tracking v9 were checked with exports from this release.

**Why might Windows show a publisher prompt?** The Alpha executable is unsigned. Verify that the ZIP came from the official release and that its checksum matches.

**How do I check the ZIP?** After downloading it, run this in PowerShell from the folder containing the ZIP.

```powershell
Get-FileHash -LiteralPath '.\AimCoach-Windows-x64-0.1.0-alpha.6-owner-preview.zip' -Algorithm SHA256
```

Compare `Hash` with the [release SHA-256 checksum](https://github.com/codestdoufu/aimcoach-desktop-downloads/releases/download/v0.1.0-alpha.6-owner-preview/SHA256SUMS.txt). The checksum identifies the release bytes. Windows publisher verification is separate.

**Which Windows computers were tested?** The standalone EXE was tested on one Windows 11 25H2 x64 computer. Higher display scaling, cross-monitor behavior, and other hardware remain unverified.

**Where can I report a problem?** Use the downloads repository issues. Include the app version, Windows version and steps to reproduce. Keep personal recordings and private information out of public reports.
