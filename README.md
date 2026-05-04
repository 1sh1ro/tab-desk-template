# Tab Desk

A customizable Chrome new tab dashboard template.

Tab Desk turns the new tab page into a local personal workspace:

- Import bookmarks from HTML, JSON, OPML, XML, CSV, or plain text URL lists.
- Upload a custom background image from the Customize panel.
- View and clean up open tabs grouped by domain.
- Save tabs for later.
- Keep a local todo list.
- Add DDL/deadline notes to calendar dates.

Everything is stored locally with `chrome.storage.local`. There is no server, account, analytics, or external sync.

## Install Locally

1. Clone this repository.
2. Open `chrome://extensions`.
3. Enable Developer mode.
4. Click Load unpacked.
5. Select the `extension/` folder.

## Customize

Open a new tab and use the Customize panel on the right:

- Import bookmarks: choose a bookmarks export file or any text file containing URLs.
- Set background: choose a local image. The extension compresses it before storing it locally.
- Reset background: returns to the default gradient background.

## Microsoft Edge Add-ons Package

Create a zip containing the contents of `extension/`, not the outer repository folder.

PowerShell:

```powershell
Compress-Archive -Path extension\* -DestinationPath tab-desk-edge-addons.zip -Force
```

Upload that zip in Microsoft Partner Center for Microsoft Edge Add-ons.

Official publishing guide:

https://learn.microsoft.com/en-us/microsoft-edge/extensions-chromium/publish/publish-extension

Developer entry point:

https://developer.microsoft.com/microsoft-edge/extensions

## Store Listing Notes

Suggested short description:

> Custom new tab dashboard with bookmark import, background photos, todos, deadlines, and tab cleanup.

Privacy disclosure:

> This extension stores user data locally in the browser using chrome.storage.local. It does not collect, sell, transmit, or share personal data.

Permissions used:

- `tabs`: read and manage open tabs for the dashboard and cleanup actions.
- `activeTab`: interact with the currently active tab when needed.
- `storage`: store bookmarks, todos, deadlines, saved tabs, and background preferences locally.

## License

MIT. Forked from Tab Out by Zara and adapted as a customizable dashboard template.
