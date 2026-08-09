# ReplyTower AI Support — Xboard plugin

AI-powered customer support for your Xboard panel: an in-panel chat widget, ticket
handling, and answers grounded in your own knowledge base.

**[Download the latest release →](https://github.com/zytakeshi/replytower-xboard-plugin/releases/latest)**

This repository distributes the installable plugin package only. The setup guide
for your panel is linked from your vendor admin page on
[replytower.com](https://replytower.com).

## Requirements

| | |
|---|---|
| Xboard | 2.0 or newer |
| PHP | 8.2 or newer |
| A ReplyTower account | sign up at [replytower.com](https://replytower.com) |

## Install

1. Download `ai-support-<version>.zip` from the
   [latest release](https://github.com/zytakeshi/replytower-xboard-plugin/releases/latest).
2. In your Xboard admin, go to **Plugin Management → Upload Plugin** and upload
   the zip. Then enable the plugin.
3. In ReplyTower, open your vendor page and click **Generate Xboard connect URL**.
4. Paste that URL into the plugin's **ReplyTower Connect URL** field and save.

Pairing completes on the next admin page load. You do not need to edit any Xboard
code, theme file, or template.

## Upgrading

Upload the newer zip the same way. Xboard only accepts a package whose version is
higher than the one installed, so download the latest release rather than
re-uploading a version you already have.

Your pairing survives upgrades, and re-saving the plugin settings will not
disconnect your panel.

## What it changes in your panel

Nothing in Xboard core. The plugin adds its own routes, its own database table for
its configuration, and mounts the chat widget through your active theme's existing
`custom_html` setting.

## Support

Questions, problems, or a panel that will not pair: contact ReplyTower support
from your vendor admin page. Please do not include your connect URL, API keys, or
any credential in a public issue.

## Security

Report a security issue privately to the address on
[airgate.dev](https://airgate.dev) rather than opening a public issue.
