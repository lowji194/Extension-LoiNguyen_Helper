# LoiNguyen Helper

[![Manifest V3](https://img.shields.io/badge/Manifest-V3-blue)](LoiNguyen_Helper.zip)

A legacy Chromium extension for configuring browser-level proxy and User-Agent settings in authorized development and Selenium testing environments.

[Tiếng Việt](README-VI.md) · [Archive](LoiNguyen_Helper.zip) · [Issues](https://github.com/lowji194/Extension-LoiNguyen_Helper/issues)

## Overview

The repository distributes a packaged extension rather than a standalone source tree. The package contains a Manifest V3 service worker and content script. It was designed for browser automation and network configuration; it is not an operating-system VPN or an anonymity service.

## Capabilities

- Browser proxy configuration.
- Runtime settings used by the original testing workflow.
- User-Agent configuration.
- WebRTC-related browser privacy settings.

The historical implementation has not been validated against current Chromium releases.

## Installation for evaluation

1. Download the included archive.
2. Extract it with a tool that supports RAR 5. Despite its filename, the current file contains RAR-format data.
3. Review the manifest and JavaScript source before loading the extension.
4. In a disposable Chromium test profile, open the extensions page, enable Developer mode and load the extracted folder containing manifest.json.

The current manifest does not declare a popup. Earlier documentation referencing popup.html should not be treated as a working entry point.

## Package layout

| File | Purpose |
| --- | --- |
| manifest.json | Extension configuration and permissions |
| background.js | Background service worker |
| content.js | Page-side integration |
| icon.png | Extension icon |

## Compatibility and security

The extension requests browser proxy, privacy, scripting, network request and broad website permissions. Review these permissions before installing. Keep proxy credentials private and use only trusted network services and authorized test sites.

For a more recent extension with a dedicated configuration interface, see [ProxyFlow](https://github.com/lowji194/Extension-ProxyFlow).

## Troubleshooting

- **Extraction fails:** use a RAR-compatible archive utility.
- **Extension will not load:** select the extracted folder containing manifest.json.
- **Settings do not apply:** inspect the extension service worker and check for browser policies or conflicting extensions.
- **Unexpected network behavior:** disable the extension and restore normal browser network settings.

## Support and licensing

Report issues with browser version, extension version and sanitized logs. Do not include proxy passwords or other credentials.

No standalone license is included. Contact the maintainer before redistributing the package.

Maintained by [lowji194](https://theloi.io.vn).
