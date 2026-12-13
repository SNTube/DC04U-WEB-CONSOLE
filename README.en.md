# DC04U Console

[中文](README.md) · **English** · [日本語](README.ja.md)

Web console for the iBasso DC04U portable DAC/amp. **Single file, front end only** — it talks to the device
over WebHID, with no backend, no network access, and nothing uploaded.

Open `index.html` from this repository in a browser that supports WebHID.

> Unofficial tool. Not affiliated with or endorsed by iBasso. Device firmware and trademarks belong to the manufacturer.

## Quick start

1. Download `index.html` (or clone this repository) and open it in **Chrome / Edge 89+**;
2. Connect the DC04U to your computer with a data cable (charge-only cables won't work — it must carry USB data);
3. The page asks for WebHID permission in the top-right corner; once granted it reads the device state automatically.

Opening the file locally is enough — no server needed. If your browser blocks a local file from accessing
the device, hosting `index.html` on any https page works too.

### Choosing the interface language

Add a query parameter, for example `index.html?lang=en`:

| Value | Interface language |
|---|---|
| `?lang=zh` | 中文 (default when omitted) |
| `?lang=en` | English |
| `?lang=ja` | 日本語 |

It only applies when **this computer has no remembered language yet** (first visit, new machine, cleared
cache) — handy for sending someone a link in a specific language. After that, the choice you make under
"Display language" on the device page wins; it is stored locally and can be cleared with "Clear console cache".

Priority: **URL parameter > remembered language > Chinese**. Opening with a parameter takes precedence and
stores it as the new memory for this computer; without a parameter the memory is read. When the language
changes, the `lang` parameter in the address bar is rewritten as well (without adding a history entry), so
copying the address at any time sends the same language to whoever opens it.

## Features

**Device options** — volume, digital filter, EQ slot, gain, DRE, S/PDIF, microphone, DAC power, amp voltage,
screen rotation / timeout / language / theme colour / theme mode, channel balance, brightness.

Writes use read-modify-write with read-back verification: read the real values of that group, replace only the
target field, read back to check, restore the original values if they differ, and log every frame sent and
received. If the firmware is not on the authorization list, the write is blocked before any packet is sent.

**Equalizer** — 10 parametric bands (type / frequency / gain / Q), 7 built-in presets plus 3 custom slots,
response curve with draggable points, official JSON import/export, Parametric EQ text import
(Equalizer APO / REW format).

**Static volume compensation** — loudness alignment by device volume step; applies only to custom presets and
is never persisted.

**Known limitation: the UAC protocol is read-only.** Writing `uacVersion` from the web page does change the value
stored on the device, but it does not trigger the firmware's "Settings updated, please reconnect USB" prompt,
leaving the display and the USB identity inconsistent in a half-applied state with nothing to remind you to
replug. The console therefore does not offer UAC switching — use the device buttons.

## About the source

The `index.html` published in this repository is **unminified and unobfuscated**: the code is readable and can be
edited directly, and saving the file takes effect immediately. It is the complete corresponding source for this
project (Corresponding Source in the AGPL sense), with no build step.

If all you want is a working console, this single file is enough.

## License

This project is licensed under the **GNU Affero General Public License v3.0 or later**.

```
Copyright (C) 2026 SNTube

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published
by the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```

Full license text: [`LICENSE`](LICENSE).

Three key points:

- **Distributing a modified version requires publishing the source.** If you change it and publish it, or host
  it for others, you must provide the complete source under the same license;
- **Providing it as a network service also requires providing the source** (AGPL section 13). If you run a
  modified version as an online service, you must offer users a way to obtain the corresponding source;
- **Commercial use requires a separate license.** For closed-source commercial use, OEM integration, or any
  commercial scenario that cannot comply with the AGPL, contact us via GitHub Issues:
  https://github.com/SNTube/DC04U-WEB-CONSOLE/issues — put "Commercial license" in the title and briefly
  describe the use (product name / closed source or not / distribution scale).

The above covers only the code owned by this project. The name and icons are not licensed with the code;
derivative works should use a different name and icons.

## Third-party components

| Component | License | Copyright |
| --- | --- | --- |
| Apache ECharts 5.6.0 | Apache-2.0 | Copyright 2017-2024 The Apache Software Foundation |
| ZRender | Apache-2.0 | Copyright (c) 2013, Baidu Inc. |
| tslib | 0BSD | Copyright (c) Microsoft Corporation |

All unmodified. Full texts and item-by-item notes: [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) and
[`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt). The full Apache-2.0 text is also appended to the end of
`index.html`, so people who download that single file still get the complete license text.

## Disclaimer

Provided as is, with no liability for device damage, data loss, or hearing damage. Confirm that your firmware
version is supported before writing device parameters; unsupported firmware is blocked by the write gate
before anything is sent.
