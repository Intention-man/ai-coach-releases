# AI Coach: install, update, uninstall

<!-- User guide. The release script (scripts/release-helper.py) copies it to the README of the public releases
repo, so links are absolute: relative ones would not open there. Do not rename the "Uninstall" heading: the browser
opens it after the extension is removed (anchor #uninstall in frontend/extension/utils/release.ts). The hidden
anchor above it is the old Russian one: 0.1.x extensions still open it. -->

AI Coach tracks which sites take your time and gently brings you back to what matters.
It has two parts: a browser **extension** and a **local server** — a program on your computer that keeps your data and decides when to step in.
Everything stays on your computer, except a day summary by an AI model that you start yourself ([what data and where it goes](https://github.com/Intention-man/ai-coach-releases/blob/main/PRIVACY.md)).

| You need | |
|---|---|
| Computer | Mac with an Apple processor (M1 or newer) or Windows 10/11 |
| Browser | Chrome or Yandex Browser; on Windows, Yandex Browser after the extension is published in the Chrome Web Store. Installing from the store in Yandex Browser is not yet checked |

## Install

1. Add the [AI Coach extension](https://chromewebstore.google.com/detail/bmgodjdodmgmcjhfenldekmifpecpofe) from the Chrome Web Store.
   For now it is shared with a list of people: sign in to the browser with the Google account you gave the developer.
2. Download the local server for your system:
   - [for Mac](https://github.com/Intention-man/ai-coach-releases/releases/latest/download/ai-coach-helper.pkg);
   - [for Windows](https://github.com/Intention-man/ai-coach-releases/releases/latest/download/ai-coach-helper-setup.exe).
3. Open the downloaded file. The system shows a warning first:
   - **Mac**: click "Done", open "System Settings → Privacy & Security", click "Open Anyway" at the bottom and again in the next window, confirm with Touch ID or your password; in the installer click "Continue" and "Install";
   - **Windows**: in the "Windows protected your PC" window click "More info", then "Run anyway"; in the installer click "Next" and "Install".
4. Open the coach page (the AI Coach icon in the browser toolbar) — the coach finds the local server by itself and connects.

Without the local server, the extension tells you what to download: the coach page shows a button for your system.

## Update

The browser updates the extension.
When a new version of the local server is out, a blue arrow appears on the AI Coach icon and an "Update" button on the coach page.
Click it and go through the installer that opens — no need to allow it in the settings a second time.

<a id="удаление"></a> <!-- cyrillic-ok: anchor of 0.1.x extensions -->

## Uninstall

Uninstalling the program keeps the collected data in the data folder; to delete it too, delete that folder ([where it is](https://github.com/Intention-man/ai-coach-releases/blob/main/PRIVACY.md)).

- **Mac**: on the coach page open "Settings" → "Remove the AI Coach local server" and confirm; then remove the extension in the browser.
  Extension already removed — in Finder press Cmd+Shift+G, paste `~/Library/Application Support/ai-coach-helper` and move this folder to the Trash.
- **Windows**: "Settings → Apps → AI Coach → Uninstall"; then remove the extension in the browser.

## Something doesn't work

[Report the problem](https://github.com/Intention-man/ai-coach-releases/issues) — what you did and what you saw.
