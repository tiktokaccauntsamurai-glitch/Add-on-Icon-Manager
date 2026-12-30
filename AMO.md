# Add-on Icon Manager on Firefox Add-ons

## Summary

Use one Firefox toolbar button to open compatible extensions based on the current website. Set your own domain rules and priorities.

## Description

**What the toolbar button does**

- **Switches automatically** — the icon and tooltip change as you move between sites and tabs.
- **Opens a matching extension** — left-click to open the first matching popup. Right-click to choose another match or edit your rules.
- **Resolves overlapping rules** — the most specific domain wins. For equal matches, move your preferred rule to the top.

**Privacy**

The manager reads the active tab address to match HTTP and HTTPS domains. Rules stay in your Firefox profile. The manager makes no network requests. When you click, it sends the chosen extension an open command, protocol version, tab ID and window ID.

**How to use**

- Install a compatible extension separately and pin Add-on Icon Manager to the toolbar in desktop Firefox 149 or later.
- Open settings from the right-click menu. Enter a domain, display name, icon and the installed extension's exact Firefox ID. Choose whether to include subdomains.
- Visit the site and click the button. On an unmatched site, the button opens settings.

**Compatibility**

The target extension must support the manager's popup command. The built-in ChatGPT and Claude rules use IDs from companion builds. Check the ID in about:support before using a preset. If you see an exclamation mark, hover over the button for the reason. The settings interface is in Russian.

[Project documentation on GitHub](https://github.com/tiktokaccauntsamurai-glitch/Add-on-Icon-Manager)

## Reviewer notes

This extension maps HTTP(S) domains to installed WebExtensions using editable rules. It updates the toolbar icon and tooltip by the active tab and lets the user choose among matching rules through the toolbar context menu. The manager itself uses no services or accounts.

- `tabs` reads the tab URL to match its domain. The manager stores rules in `storage.local` and uses `menus` for the toolbar context menu.
- The manager sends only the protocol command, protocol version, tab ID and window ID to the chosen local extension after a user click. The package contains readable JavaScript, HTML, CSS and an SVG icon.
- To test, use desktop Firefox 149+ and load the manager and the companion builds of ChatGPT Exporter 0.1.1 and Claude Exporter 0.8.1 temporarily in the same profile via `about:debugging#/runtime/this-firefox`.
- Pin the manager and unpin the exporters. Open `https://chatgpt.com/` and click the manager to see the ChatGPT Exporter popup. Repeat on `https://claude.ai/login` for the Claude Exporter popup. Popup opening can be verified without signing in or exporting chats.
- On a site without a rule, the toolbar click opens the manager's options. The options page supports adding, prioritizing and deleting mappings. The preset button restores missing exporter rules.

## Release files

Use `dist/addon-icon-manager-0.2.0.zip` for desktop Firefox 149+. See the [setup guide](README.md) for current store IDs. The companion builds used by the integration test have different versions from the store releases.
