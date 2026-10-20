# Shipyard 0.5.0

Mac and Windows downloads are in one release again. 0.4.0 shipped for Windows only. 0.5.0 has the same features for both. If you are on a Mac and still on 0.3.0, this is the update that brings you the changes below.

| Download | For |
| --- | --- |
| `Shipyard-0.5.0-win-x64-Setup.exe` | Windows installer |
| `Shipyard-0.5.0-win-x64.zip` | Windows, no install |
| `Shipyard-0.5.0-mac-arm64.dmg` | Mac with Apple Silicon (M1 and later) |
| `Shipyard-0.5.0-mac-arm64.zip` | Mac with Apple Silicon, no installer |
| `Shipyard-0.5.0-mac-x64.dmg` | Mac with an Intel processor |
| `Shipyard-0.5.0-mac-x64.zip` | Mac with an Intel processor, no installer |

## Less reading, same safety

Shipyard used to explain itself a lot. Every screen had boxes of text telling you what was about to happen and why, and after a while you stopped reading them. This release cuts that down.

- **One line per warning.** Before an upload, each thing worth knowing is now a single line. If you want the full story, click the line and it opens. If you don't, it stays out of your way.
- **The button tells you what it does.** The upload button now reads "Upload 2 depots" or "Upload 2 depots, set live on develop", so you no longer need a box above it saying the same thing.
- **Only the option you picked explains itself.** When choosing between uploading and going live, the consequence appears under your choice, not under both.
- **Quieter everywhere else.** The Build, Builds, Settings and setup screens follow the same rule: a short line, and the detail one click away. Repeated reminders were removed.

## Fixes

- **Git LFS is found on a Mac.** Opened from Finder, Shipyard could not see a git-lfs installed with Homebrew, and Doctor said "Git LFS is not working here". It now looks in Homebrew's folders itself.
- When a Mac build and its DLC were both missing from a release, the warning said "macos, macos". It now names the DLC properly.

## Installing

Neither build is signed with a certificate, so both operating systems warn the first time you open it.

- **Windows** shows a SmartScreen warning. Choose **More info**, then **Run anyway**.
- **macOS**: right-click the app and choose **Open** instead of double-clicking. If macOS says the app is *damaged*, it isn't. That is what it says about any app downloaded without a certificate. Run this once in Terminal:

```
xattr -dr com.apple.quarantine "/Applications/Shipyard.app"
```

Verify the download against `SHA256SUMS.txt` if you want to be sure it is the file we uploaded.

Full list of changes in [CHANGELOG.md](https://github.com/nielss94/Shipyard/blob/main/CHANGELOG.md).
