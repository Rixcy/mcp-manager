<picture>
  <source media="(prefers-color-scheme: light)" srcset=".github/banner-light.png">
  <img alt="MCP Manager — Keep MCP servers in sync across Claude Code and Codex" src=".github/banner.png" width="100%">
</picture>

A native macOS menu bar app that keeps your MCP servers in sync across **Claude Code** and **Codex**, and lets you connect to any of them to test their tools live.

<table>
  <tr>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/main-window-light.png">
        <img alt="MCP Manager listing global MCP servers shared by Claude and Codex" src="assets/screenshots/main-window-dark.png">
      </picture>
      <br><sub>Global &amp; project MCP sync</sub>
    </td>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/server-light.png">
        <img alt="The demo server connected, with its tools listed and the echo tool's form open" src="assets/screenshots/server-dark.png">
      </picture>
      <br><sub>Live MCP client &amp; tool runner</sub>
    </td>
  </tr>
</table>

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/rixcy/mcp-manager/main/install.sh | bash
```

Requires macOS 14+ and Xcode Command Line Tools (`xcode-select --install`); builds locally from source. Launch via `mcp-manager open` or the menu bar (Settings on ⌘, while the window is open). Run the command again or `mcp-manager update` to update.

## What it does

- **Global & project sync:** add, edit, reorder, and sync servers in `~/.claude.json`, `.mcp.json`, and Codex's `config.toml` in place — preserving comments with automatic backups in `~/Library/Application Support/MCP Manager/Backups/`.
- **Live MCP client:** connect on demand over stdio, HTTP, or SSE (OAuth tokens stay in your login keychain; secrets are scrubbed from logs) to run tools from a form or raw JSON and read resources, prompts, and logs.

## Uninstall

```sh
rm -rf ~/Applications/"MCP Manager.app" ~/.local/share/mcp-manager ~/.local/bin/mcp-manager
```

## Develop

```sh
./install.sh            # build and install this checkout
bin/test                # core tests
bin/capture /tmp/shots  # screenshot the app in the background
MCP_MANAGER_HOME="$(bin/fixture-home "$(mktemp -d)")" mcp-manager open  # try with sample configs
```

Plain `swiftc` with no SwiftPM or Xcode project: `Sources/Core` holds the config stores and MCP client, `Sources/App` the SwiftUI app.
