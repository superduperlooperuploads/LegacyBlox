# LegacyBlox

A Chrome/Edge extension that restyles roblox.com with a classic look. It is a visual skin that runs only in your browser.

> Not affiliated with, endorsed by, or sponsored by Roblox Corporation. Roblox is a trademark of Roblox Corporation.

## Features

- Blue top bar with a tab-style menu (Home, Games, Catalog, Develop, Robux)
- Gray page background with flat white panels
- Squarer buttons and thumbnails
- A cosmetic "Tix" badge in the header
- Toolbar popup to turn the theme on or off, show or hide the badge, and edit the badge text

## Install

1. Download `LegacyBlox.zip` from the [Releases](../../releases) page and unzip it.
2. Open `chrome://extensions` (or `edge://extensions`) and turn on **Developer mode**.
3. Click **Load unpacked** and select the unzipped folder.
4. Open roblox.com. Click the extension icon to change settings.

## Limitations

- This is a skin only. The original legacy site no longer exists on Roblox's servers, and old features can't be restored from the browser.
- The Tix badge is cosmetic. Tix no longer exists, so it can't be earned or spent, and the number is just text you type in the popup.
- Roblox changes its page markup often. If part of the page stops matching, edit the selectors in `legacy.css`.

## Privacy

LegacyBlox collects no data and makes no network requests. It only stores your settings using the browser's `storage` permission and only runs on roblox.com.

## Files

| File | Purpose |
| --- | --- |
| `manifest.json` | Extension manifest (Manifest V3) |
| `legacy.css` | The classic styling |
| `content.js` | Applies the theme and adds the Tix badge |
| `popup.html` / `popup.js` | Settings popup |

## Contributing

Selector fixes for new Roblox layouts are welcome. Open an issue or pull request.
