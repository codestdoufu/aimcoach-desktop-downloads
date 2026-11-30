# AimCoach Desktop 0.1.0-alpha.6-owner-preview · Windows x64 Alpha

Read the [AimCoach Desktop Public Alpha License](https://github.com/codestdoufu/aimcoach-desktop-downloads/blob/main/AIMCOACH-LICENSE.txt) before downloading. The license is also attached as `AIMCOACH-LICENSE.txt`.

This is the first public Windows Alpha. The binary retains the version `0.1.0-alpha.6-owner-preview` and Windows file version `0.1.0.6`. The original owner-tested ZIP is distributed byte-for-byte. Its `README-FIRST.txt` describes the earlier private preview. This release and the Public Alpha License govern this public distribution.

## Download and start

- Download the attached `AimCoach-Windows-x64-0.1.0-alpha.6-owner-preview.zip` (38,339,485 bytes). `SHA256SUMS.txt` gives the expected SHA-256.
- Extract all files to a writable folder and run `AimCoach.exe` from that folder. Local training works without an account, network connection, Godot editor or Python installation.
- Choose **Start aim practice** for the 12-click Benchmark. Enter your mouse sensitivity at Ready and start. Move the mouse to aim with the fixed crosshair. Esc stops practice and releases the pointer.
- Use **Replay** to review a run. **Save practice** explicitly writes JSON and CSV on your device. **Saved** reopens the original recording read-only. The default recording folder is `%APPDATA%\Godot\app_userdata\AimCoach\sessions`.

The ZIP was built on **November 29, 2026 at 19:49:54 EST** (November 30 at 00:49:54 UTC) and published on **November 29, 2026 at 20:10:49 EST** (November 30 at 01:10:49 UTC). GitHub's automatic source archives contain the public distribution documentation. The attached Windows ZIP is the runnable download.

## What was verified

Standalone smoke testing covered startup on Windows 11 25H2 x64, entry to all six Angular modes, Benchmark and Tracking completion, replay, explicit local saving, read-only reopening and normal exit. Representative v6 Benchmark and v9 Tracking recordings were opened in the Web analyzer. The owner personally tested this archive before authorizing publication.

## Alpha limitations and notices

- The EXE is unsigned. Windows may show a publisher or reputation prompt.
- A second computer, higher display scaling, cross-monitor behavior and sustained performance on other hardware remain unverified. Web import testing for this build covered v6 and v9.
- Studio results are temporary. Desktop records stay on your device unless you choose to share them.
- Preserve `THIRD-PARTY-NOTICES.txt` from the ZIP. Godot and other included components retain their own licenses. [Godot 4.7.2 source and license files](https://github.com/godotengine/godot/tree/4.7.2-stable)

For reproducible issues, include the app version, Windows version and the steps to reproduce. Keep personal recordings and private data out of public reports.
