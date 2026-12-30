# Add-on Icon Manager for Firefox

Use one Firefox toolbar button to open compatible extensions based on the current website. Set your own domain rules and priorities.

[Install from Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/менеджер-иконок-аддонов/) · Desktop Firefox 149+ · [Report an issue](https://github.com/tiktokaccauntsamurai-glitch/Add-on-Icon-Manager/issues)

## Table of contents

- [Features](#features)
- [Quick start](#quick-start)
- [Compatible extensions](#compatible-extensions)
- [Privacy and permissions](#privacy-and-permissions)
- [Troubleshooting](#troubleshooting)
- [Integration protocol](#integration-protocol)
- [Development](#development)

## Features

| Action | Result |
| --- | --- |
| Switch tabs or navigate | The button updates its icon and tooltip for the current HTTP or HTTPS domain. |
| Left-click | Open the first matching extension's popup, or settings if no rule matches. |
| Right-click | Choose another matching extension or open settings. |
| Reorder rules | The most specific domain wins. For equal domains, the first rule wins. |

## Quick start

1. Install a compatible extension separately in the same Firefox profile. Pin the manager to your toolbar.
2. Right-click the button and open settings. The current settings interface is in Russian.
3. Enter a domain without a path or port, the extension's Firefox ID, a display name and a button symbol. Clear the subdomain checkbox for an exact match.
4. Save the rule, visit the site and click the button. Once the popup works, you can unpin the individual extension.

## Compatible extensions

| Website | Extension | Firefox ID |
| --- | --- | --- |
| `chatgpt.com` | [Private ChatGPT Exporter](https://addons.mozilla.org/en-US/firefox/addon/chatgpt-private-exporter/) | `chatgpt-exporter@tiktokaccauntsamurai-glitch.github.io` |
| `claude.ai` | [Private Claude Exporter](https://addons.mozilla.org/en-US/firefox/addon/privateclaudeexporter/) | `claude-exporter@local` |
| `chat.qwen.ai`, `chat.deepseek.com`, `www.kimi.com`, `www.kimi.ai` | [China AI Private Chat Exporter](https://addons.mozilla.org/en-US/firefox/addon/china-ai-private-chat-exporter/) | `qwen-deepseek-kimi-exporter@local` |

Create a separate rule for each domain. **The bundled ChatGPT preset uses the older companion ID** `chatgpt-exporter@local`. For the store version, add the ID above and move that rule to the top or remove the older rule.

## Privacy and permissions

The manager makes no network requests. It uses `tabs` to match the current address, `storage` to keep rules in your Firefox profile and `menus` for the toolbar context menu. A click sends only a command, protocol version, tab ID and window ID to the chosen extension. Each extension manages its own permissions.

## Troubleshooting

An **!** badge means the target did not confirm the command. Hover over the button for details. Check the installed extension ID in `about:support`, confirm that the extension is enabled and verify that it supports the command below. An ID alone cannot make an arbitrary extension open its popup.

## Integration protocol

The manager calls `browser.runtime.sendMessage(addonId, message)` with a message like this one.

```json
{
  "type": "addon-icon-manager.open-popup",
  "version": 1,
  "tabId": 42,
  "windowId": 3
}
```

Listen on `browser.runtime.onMessageExternal`. Check that `sender.id` is `addon-icon-manager@local`, validate the command and version, and confirm the tab is still active in the specified window on a supported site. Open the popup and return `{ ok: true }` or `{ ok: false, error: "Reason" }`.

## Development

Load `manager/manifest.json` temporarily from `about:debugging#/runtime/this-firefox`. Build the manager ZIP in PowerShell. The integration test requires Node.js 20+, Firefox and both companion ZIPs shown below.

```powershell
New-Item -ItemType Directory -Force dist | Out-Null
$version = (Get-Content -Encoding UTF8 manager/manifest.json -Raw | ConvertFrom-Json).version
tar.exe -a -cf "dist/addon-icon-manager-$version.zip" -C manager manifest.json background.js rules.js options.html options.js options.css icon.svg
node tests/firefox-integration.mjs dist/addon-icon-manager-0.2.0.zip dist/chatgpt-exporter-0.1.1.zip dist/claude-exporter-0.8.1.zip
```

See [Firefox Add-ons notes](AMO.md) for the store description and review steps.
