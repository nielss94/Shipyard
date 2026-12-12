# Shipyard 0.7.0

Fixes from the first real Windows build driven by an AI agent. If you build from a commit with git submodules, or drive `shipyard` from a script, update.

| Download | For |
| --- | --- |
| `Shipyard-0.7.0-win-x64-Setup.exe` | Windows installer, puts `shipyard` on your PATH |
| `Shipyard-0.7.0-win-x64.zip` | Windows, no install |
| `Shipyard-0.7.0-mac-arm64.dmg` | Mac with Apple Silicon (M1 and later) |
| `Shipyard-0.7.0-mac-arm64.zip` | Mac with Apple Silicon, no installer |
| `Shipyard-0.7.0-mac-x64.dmg` | Mac with an Intel processor |
| `Shipyard-0.7.0-mac-x64.zip` | Mac with an Intel processor, no installer |

**Both machines in a handoff need 0.7.0.** 0.6.0 cannot read a build that records submodules, or a `publish.config.json` that sets `dirtyPaths`.

## Builds

- **Submodules are fetched.** A build from a commit (`--ref`) now fetches every git submodule after the checkout and records each one's commit with the build. Before, Unity failed with "type or namespace not found" for code inside a submodule.
- **Doctor checks submodules.** A submodule that is not checked out yet must be reachable, or `doctor --for build:<platform>` says so. If git is refused, for example with no SSH key, it exits 3 and names the URL.
- **Compile errors name the file.** Each C# error arrives as an `error` event with file, line and code. The build fails as `compile-failed`, lists the first errors, and the fix names the first file.
- **Only game files count as uncommitted changes.** By default that is `Assets/`, `Packages/` and `ProjectSettings/`. A refused build lists the files. Change it with `dirtyPaths` in `publish.config.json`.
- **Files Unity rewrites no longer mark a build dirty.** Shipyard reads the state of your project before Unity starts.
- **`shipyard build-all --app-version X`** builds every platform this machine can make, plus its DLC, at one version. A platform this machine can never build is skipped and does not fail the run.

## The command line

- **`shipyard builds`** lists this project's builds only. `--all` lists every project, `--latest` keeps the newest per platform, and `nextVersion` suggests the next version.
- **On Windows only `shipyard.cmd` is on your PATH.** 0.6.0 also shipped an extensionless script there, which Python's `shutil.which("shipyard")` found and could not run (WinError 193). In Git Bash, type `shipyard.cmd`. If you unpack the zip, use a new folder, not your 0.6.0 one.
- **The installer's last page** says that programs already open must be restarted to find `shipyard`, and shows the full path to `shipyard.cmd`.
- **`Shipyard.exe --help`** prints a pointer to `shipyard` and exits, without opening the app.

## Not yet tried on real hardware

These were tested against stand-ins only. Please report what you see:

- `shipyard build --ref <commit>` on a project with a git submodule.
- `shipyard doctor --for build:windows` on a machine without the SSH key for a submodule. It should exit 3 within seconds.
- A real C# compile error reported with its file and line.
- `shipyard build-all` with a DLC build.
- The installer's last page, and `Shipyard.exe --help` in cmd and PowerShell.

## Installing

Neither build is signed with a certificate, so both operating systems warn the first time you open it.

- **Windows** shows a SmartScreen warning. Choose **More info**, then **Run anyway**.
- **macOS**: right-click the app and choose **Open** instead of double-clicking. If macOS says the app is *damaged*, it isn't. That is what it says about any app downloaded without a certificate. Run this once in Terminal:

```
xattr -dr com.apple.quarantine "/Applications/Shipyard.app"
```

Verify the download against `SHA256SUMS.txt` if you want to be sure it is the file we uploaded.

Full list of changes in [CHANGELOG.md](https://github.com/nielss94/Shipyard/blob/main/CHANGELOG.md).
