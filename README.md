# ClaudeBar

<img width="340" alt="ClaudeBar menu showing the provider selector, OpenAI logo, and Codex 5-hour and weekly usage gauges" src="docs/images/claudebar.png" />

A tiny macOS menu-bar app that shows **Claude, Codex, or Antigravity** usage limits. Select a provider in the menu; its logo (Claude starburst, OpenAI Blossom for Codex, or Antigravity mark) and usage gauges appear in the menu bar. Your selection is remembered across launches.

The menu bar shows usage gauges with percentages used. Claude shows 5-hour and weekly windows; Codex shows the windows available for your account; Antigravity shows Gemini 5-hour and weekly windows in the menu bar and all model-group windows (Gemini and Claude/GPT) in the dropdown. Click it to see larger dials with reset times, a last-updated time, and Refresh / Quit items. Gauges turn green below 50%, orange below 80%, and red at 80% and above.

## Requirements

- macOS 13 Ventura or later
- Xcode command line tools (`xcode-select --install`) when building from source
- For Claude: [Claude Code](https://claude.com/claude-code), logged in with a Claude account
- For Codex: Codex CLI installed and logged in with a ChatGPT account (`codex login`). API-key logins do not provide ChatGPT usage limits.
- For Antigravity: [Antigravity CLI](https://antigravity.google) (`agy`) installed and logged in (`agy login`).

Choose **Connect Claude…**, **Connect Codex…**, or **Connect Antigravity…** to copy the login command. Run it in Terminal, then choose **Refresh**. Existing CLI logins are reused automatically. All providers can remain signed in; selecting one changes the displayed usage.

## Download

Download a ZIP from the [latest release](https://github.com/manosriram/claudebar/releases/latest): **arm64** for Apple Silicon, **x86_64** for Intel, or **universal** for either. Extract it, move `ClaudeBar.app` into Applications, and open it. Linux is not currently supported.

Release builds are ad-hoc signed and are not notarized by Apple. If macOS blocks the first launch, attempt to open the app, then choose **Open Anyway** under System Settings → Privacy & Security if you trust the download. Each release includes SHA-256 checksums.

## Build and run

```sh
make run        # build and launch
make install    # copy ClaudeBar.app to /Applications
make clean      # remove the built app
make release    # build Intel, Apple Silicon, and universal ZIPs in dist/
```

Or without make: `./build.sh && open ClaudeBar.app`.

The app runs only in the menu bar and has no Dock icon. To quit, choose **Quit** (⌘Q) from its menu. To start it at login, add `ClaudeBar.app` under System Settings → General → Login Items.

To publish a release, update `VERSION` and `RELEASE_NOTES.md`, commit the changes, then push a matching tag (for example, `v1.1.0`). The release workflow builds and verifies all three macOS archives and publishes them with checksums. Running the workflow manually builds downloadable workflow artifacts without publishing a release.

## How it works

- **Auth:** reuses Claude Code's OAuth token. It reads `~/.claude/.credentials.json` if that file exists, otherwise the `Claude Code-credentials` item in the macOS Keychain (macOS may ask you to allow access the first time).
- **Data:** calls `https://api.anthropic.com/api/oauth/usage` and reads `five_hour` and `seven_day` utilization and reset times.
- **Codex:** uses the documented [Codex app-server](https://developers.openai.com/codex/app-server) `account/rateLimits/read` method over a local process. Codex handles authentication and token refresh. The app looks for `codex` on PATH, in Homebrew locations, and inside `/Applications/Codex.app`.
- **Antigravity:** runs `agy usage --json` via the local Antigravity CLI and converts `remaining_fraction` values into percent used across each reported model group. The app looks for `agy` on PATH, in `~/.local/bin`, and in Homebrew locations.
- **Refresh:** every 5 minutes, or on demand with **Refresh** (⌘R).

The Claude token is sent only to `api.anthropic.com`. Codex and Antigravity credentials are managed by their local CLI processes; ClaudeBar does not read or store them.

## Troubleshooting

| Menu shows | Meaning |
|---|---|
| `No Claude Code login found` | No credentials found. Run `claude` and log in. |
| `Token expired – run claude once` | The OAuth token expired. Running `claude` refreshes it. |
| `HTTP <code>` | The usage endpoint returned an error, or there was no network (`HTTP 0`). |

Claude uses an undocumented endpoint, so its integration may stop working if that endpoint changes. Codex requires a CLI version supporting the app-server usage method. Failed refreshes hide old gauges to avoid displaying stale usage.
