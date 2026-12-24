# Claude Profiles

Create launchers for multiple Claude Desktop accounts from one JSON file, on macOS and Windows. Each launcher has a tinted Claude icon, its own name, and a persistent profile, so you can run accounts side by side without signing out.

The same file can also create Claude Code commands such as `claude2`, each with its own sign-in, and let one instance hand tasks to another as a subagent. See [Claude Code commands](#claude-code-commands-claude2).

## Configuration

Everything runs from one menu: double-click **Claude Profiles - macOS.command** on macOS or **Claude Profiles - Windows.cmd** on Windows, then choose an action (**Create launchers**, **Create CLI commands**, **Delete a profile**, and on Windows **Sign in a profile**). From a terminal, pass the action directly, e.g. `create` or `delete work --dry-run`; `--help` lists them.

Create `config.json` from `config.example.json` and fill in your configuration. Both platforms use the same file.

```json
{
  "apps": [
    { "profile": "default", "name": "Claude - Personal", "color": "#247DE8" },
    { "profile": "work", "name": "Claude - Work", "color": "#9346CF" }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `profile` | Unique data folder under `~/.claude-instances/` (Windows: `%USERPROFILE%\.claude-instances\`). Use `default` for your existing Claude session. 1–64 lowercase letters, numbers, or hyphens. |
| `name` | Full launcher name, e.g. `Claude - Work`, without `.app` or `.lnk`. |
| `color` | Hex color in `#RRGGBB` format. |

Add entries for more accounts, order matters. A name change replaces the old installed launcher.

## macOS

### Setup

Requires macOS, Claude Desktop in `/Applications` or `~/Applications`, and Apple's Command Line Tools (`xcode-select --install`).

Choose **Create launchers** to generate one app per config entry and install them automatically in `~/Applications`.

Temporary files in `.build/` are cleaned up automatically, including on failure. Run one build at a time.

### Dock behavior

Colored icons belong to the launchers. Each launcher starts the original Claude app, so running instances appear separately in the Dock with Claude's original icon; they do not attach to the pinned colored launcher. Pinning a launcher does not change this behavior. Use Finder or Raycast to select a profile by its launcher name.

### First login

Quit other Claude instances before signing in to a new profile: `claude://` login links can open the wrong instance. Once signed in, launch accounts side by side. Repeat this precaution when signing in again.

### Remove

Choose **Delete a profile**, pick a profile, and type the requested confirmation. Quit the selected profile first; other Claude profiles can stay open. The script moves the profile's local data and its generated/installed launchers to Trash, then removes its config entry. Selecting `default` removes your regular Claude Desktop session's local data. The original Claude app and online account are kept.

Preview without changes: `"./Claude Profiles - macOS.command" delete work --dry-run`.

To remove only a launcher, delete its config entry and rebuild, then delete the installed shortcut from `~/Applications` yourself.

## Windows

### Setup

Requires Windows 10 or 11 and Claude Desktop from claude.ai/download (Microsoft Store/MSIX or the older installer). Nothing else to install: the scripts use the built-in Windows PowerShell.

Choose **Create launchers** to generate one shortcut per config entry in `apps\` and install them in the Start Menu under **Claude Profiles**. Type a launcher's name in Start to open it, or right-click it to pin it to Start or the taskbar. Tinted icons are stored in `%LOCALAPPDATA%\ClaudeProfiles\icons`.

With the MSIX version of Claude, shortcuts start Claude through its `claude-desktop.exe` app execution alias. If the script says the alias is off, turn it back on in **Settings > Apps > App execution aliases**.

### Taskbar behavior

As on macOS, running instances share Claude's original icon and group under one Claude taskbar button; they do not attach to a pinned colored shortcut. Each profile keeps its own window, sign-in, and settings.

### First login

On Windows, `claude://` sign-in links always open the `default` profile, even when only another profile is running. If a profile's sign-in sends you through the browser:

1. Quit the other Claude profiles: right-click Claude's tray icon and choose **Quit**. Closing the window is not enough.
2. Choose **Sign in a profile** in the menu, then the profile. It starts that profile if needed.
3. Sign in from that profile's window. When the browser asks to open Claude, allow it. The helper stops the `default` instance that Windows starts for the link and passes the link to your profile. If the browser shows the link instead, paste it into the helper window.
4. Press Enter in the helper window when you are signed in.

Sign-in is kept in the profile; afterwards, use the launchers side by side. Repeat these steps when signing in again.

### Remove

Choose **Delete a profile**, pick a profile, and type the requested confirmation. Quit the selected profile first (tray icon > **Quit**); other Claude profiles can stay open. The script moves the profile's local data, its generated/installed shortcuts, and its icon to the Recycle Bin, then removes its config entry. Selecting `default` removes your regular Claude Desktop session's local data. The original Claude app and online account are kept.

Preview without changes, from a terminal: `"Claude Profiles - Windows.cmd" delete work --dry-run`.

To remove only a launcher, delete its config entry and rebuild, then delete the shortcut from the Start Menu's **Claude Profiles** folder yourself.

## Claude Code commands (claude2)

Claude Code reads its sign-in, settings, and history from the folder in `CLAUDE_CONFIG_DIR`. **Create CLI commands** writes one small command per entry of the `cli` section, such as `claude2`, that points Claude Code at its own folder. `claude` keeps your first account, `claude2` signs in with a second one, and both can run at the same time.

```json
"cli": {
  "binDir": "~/.local/bin",
  "commands": [
    {
      "command": "claude2",
      "configDir": "~/.claude2",
      "share": ["CLAUDE.md", "settings.json", "agents", "commands"],
      "subagentOf": ["claude"]
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `binDir` | Folder for the commands; it must be in `PATH`. Default `~/.local/bin`, where the native Claude Code installer also puts `claude`. |
| `command` | Command name: lowercase letters, numbers, or hyphens, starting with a letter. `claude` itself is taken. |
| `configDir` | The profile folder. Default `~/.<command>`. Use `"default"` for a command that opens your regular `~/.claude` profile, for example `claude1`, so a second profile can call back into the first. |
| `share` | Optional. Files or folders of `~/.claude` to link into this profile, so both profiles use the same copy. The sign-in (`.credentials.json`) is never shared. Existing files in the profile are never replaced. |
| `subagentOf` | Optional. Commands whose Claude may delegate to this one: `"claude"` for your regular profile, or another command from the list. Each gets an `ask-<command>` skill. |
| `description` | Optional. One line added to the skill's description, such as `"Max plan account: use it for long refactors."` |

Run **Create CLI commands** (`cli` from a terminal; `--validate` checks the file only). Then run `claude2` once in a terminal and sign in with the second account; `claude2 auth status` shows which profile and account it uses. Run the action again after any change: it rewrites the commands and skills it made, and removes the ones you deleted from the file. It never touches files it did not create.

On Windows each command is a `.cmd` file for PowerShell and cmd, plus a shell script for Git Bash, which Claude Code uses for its Bash tool. Shared folders are directory junctions. Shared files are symbolic links when Windows allows it (Developer Mode, in **Settings > System > For developers**), otherwise hard links, which stop being shared if a program replaces the file. On macOS and Linux the commands are shell scripts and shared items are symbolic links; the action needs `python3` (on macOS, from the Command Line Tools). On Linux, run `python3 scripts/unix/generate-cli.py`.

### Use one instance as a subagent of another

With `"subagentOf": ["claude"]`, your regular Claude Code gets an `ask-claude2` skill. Ask it to "have claude2 review this branch" or "hand the test fixes to claude2", and it runs `claude2 -p` in the same folder with a self-contained brief, reads the answer, and can follow up in the same conversation. The work runs on the second account's usage limits. Several delegated tasks can run in the background at the same time.

Each delegated call asks for permission to run `claude2` like any other command. To allow it, add `"Bash(claude2 *)"` to `permissions.allow` in `~/.claude/settings.json`.

The delegated instance runs non-interactively, so a tool that would need your approval is refused. The skill tells Claude which flags to pass for read-only work (`--disallowedTools`) and for edits (`--permission-mode acceptEdits`).

Profiles can call each other, but each command refuses to run more than two levels deep (`CLAUDE_PROFILE_DEPTH`), so two profiles cannot keep calling each other. If you share the `skills` folder, `ask-claude2` also appears inside `claude2`; the skill tells it not to call itself.

### Remove

Delete the entry from `cli` and run **Create CLI commands** again: its command and skills are removed. The profile folder, with its sign-in and history, stays; delete it yourself if you no longer need it.

---

Based on [Philipp Stracker's `--user-data-dir` approach](https://philippstracker.com/multiple-claude-instances/). The CLI commands use Claude Code's `CLAUDE_CONFIG_DIR` setting. This is an unofficial launcher; Claude updates may affect profile isolation, MCP, or Cowork behavior.
