# Shipyard 0.6.0

Shipyard now comes with its command-line tool, and that tool is built to be driven by a script or an AI agent as well as by you.

| Download | For |
| --- | --- |
| `Shipyard-0.6.0-win-x64-Setup.exe` | Windows installer, puts `shipyard` on your PATH |
| `Shipyard-0.6.0-win-x64.zip` | Windows, no install |
| `Shipyard-0.6.0-mac-arm64.dmg` | Mac with Apple Silicon (M1 and later) |
| `Shipyard-0.6.0-mac-arm64.zip` | Mac with Apple Silicon, no installer |
| `Shipyard-0.6.0-mac-x64.dmg` | Mac with an Intel processor |
| `Shipyard-0.6.0-mac-x64.zip` | Mac with an Intel processor, no installer |

## `shipyard` in your terminal

The installed app carries the `shipyard` command and runs it on its own runtime, so you need no Node install.

- **Windows:** the installer adds it to your PATH. Open a new terminal and run `shipyard --version`.
- **Mac:** move Shipyard to Applications, then choose **Help → The shipyard command → Install**.

`shipyard --version` prints the app version it belongs to, so you can tell whether the command matches the app.

## For scripts and AI agents

- **`--json` on every command.** One result object on stdout, with `schemaVersion`. Long jobs print one JSON event per line on stderr, and every job writes its full log to a file named in the result.
- **Exit codes you can branch on:**

| Exit | Meaning |
| --- | --- |
| 0 | Done, or ready |
| 1 | Failed. The JSON says why and how to fix it |
| 2 | Wrong command line |
| 3 | A person has to act: Steam sign-in, a Steam Guard code |
| 4 | Busy: Unity has the project open, or another Shipyard job is running |

- **Nothing waits for a keyboard.** Where Steam would ask for a code, Shipyard stops and names the command a person must run.
- **`doctor --for build:windows`** answers whether this machine can do that one thing. A platform this machine can never build no longer makes `doctor` fail.
- **Safe defaults.** `publish` shows its plan and uploads only with `--yes`. It refuses `default` and any branch not in `publish.config.json`. `--build <id>` publishes exactly the build you checked. `build` refuses uncommitted changes unless you pass `--allow-dirty`.
- **New commands:** `builds`, `status`, `skill show`, and `skill install claude`, which writes a Claude Code skill into your project.
- **The app and the command line share settings and one job lock**, so the builder account you set in the app is used by `shipyard publish`, and a build in one is seen by the other.

## Easier to use

- Closed projects can be opened again from the start screen.
- Keyboard focus is visible on every field.
- A disabled button says why in plain text, not only in a tooltip.
- Deleting a template or cancelling a running job asks for a second click.
- The build version starts at your newest build's version.
- The live log keeps scrolling on long builds.
- Faint text has more contrast.
- With a Git ref filled in, the Build screen no longer warns that uncommitted changes will be lost. They never were.

## Not yet tried on real hardware

These parts were tested against stand-ins only. Please report what you see:

- The Windows installer's PATH entry, and `shipyard` in PowerShell, cmd and Git Bash.
- Exit 4 while a real Unity editor has the project open.
- Exit 3 on a real Steam Guard prompt during an upload.

## Installing

Neither build is signed with a certificate, so both operating systems warn the first time you open it.

- **Windows** shows a SmartScreen warning. Choose **More info**, then **Run anyway**.
- **macOS**: right-click the app and choose **Open** instead of double-clicking. If macOS says the app is *damaged*, it isn't. That is what it says about any app downloaded without a certificate. Run this once in Terminal:

```
xattr -dr com.apple.quarantine "/Applications/Shipyard.app"
```

Verify the download against `SHA256SUMS.txt` if you want to be sure it is the file we uploaded.

Full list of changes in [CHANGELOG.md](https://github.com/nielss94/Shipyard/blob/main/CHANGELOG.md).
