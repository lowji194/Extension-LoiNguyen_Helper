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

## Original configuration model

The original Vietnamese documentation describes both static settings in background.js and runtime settings through a content-script integration. These settings were intended for authorized browser and Selenium tests:

| Setting | Original purpose |
| --- | --- |
| StopProxy | Toggle use of the configured proxy |
| UserAgent | Set or clear a User-Agent override |
| SetProxy | Update the configured proxy |

The source archive does not contain popup.html, so the old Selenium snippets navigating to that URL are not valid for the current package. The extension uses a background service worker and content script instead.

### Testing with Selenium

The original project targets both Selenium C# and Selenium Python. Create an isolated test profile, load the inspected extension source, and verify behavior on an authorized test page using your own proxy configuration. Do not use normal browsing profiles or production credentials. The old sample scripts remain in the Vietnamese documentation for reference, but require review before use.

### Manifest permissions

The packaged manifest is version 3, extension version 1.0. Permissions include storage, webRequest, webRequestAuthProvider, proxy, tabs, scripting, alarms and privacy, plus broad host access. It declares background.js as the service worker and content.js as a content script.

The broad permission set means the package should be reviewed before installation. Browser policies and Chromium changes can affect proxy and User-Agent handling.

## Support and licensing

Report issues with browser version, extension version and sanitized logs. Do not include proxy passwords or other credentials.

No standalone license is included. Contact the maintainer before redistributing the package.

Maintained by [lowji194](https://theloi.io.vn).

## Support the project

If this project is useful, consider starring the repository, reporting issues or supporting ongoing development.

---

## ☕ Buy me a coffee

If you find this project useful, consider buying me a coffee to support its maintenance and development. Thank you!

<div align="center">
<a href="https://theloi.io.vn/pay/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/header-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/header-light.svg?lang=en" alt="Support open source" width="100%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=banh-mi"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/banh-mi-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/banh-mi-light.svg?lang=en" alt="Treat a banh mi – 10,000 VND" width="48%"></picture></a>
<a href="https://theloi.io.vn/pay/?tier=ca-phe"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/ca-phe-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/ca-phe-light.svg?lang=en" alt="Buy a coffee – 25,000 VND" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=pho"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/pho-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/pho-light.svg?lang=en" alt="Treat a bowl of pho – 50,000 VND" width="48%"></picture></a>
<a href="https://theloi.io.vn/pay/?tier=bua-an"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/bua-an-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/bua-an-light.svg?lang=en" alt="Treat a nice meal – 100,000 VND" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=tuy-tam"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/tuy-tam-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/tuy-tam-light.svg?lang=en" alt="Custom support" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/footer-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/footer-light.svg?lang=en" alt="VietQR, PayPal and USDT" width="100%"></picture></a>
</div>
