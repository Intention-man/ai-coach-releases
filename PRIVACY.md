# What data AI Coach collects

<!-- Privacy policy. The release script (scripts/release-helper.py) copies it to PRIVACY.md of the public releases
repo, so links are absolute. -->

In short: the coach remembers which sites you spent time on and for how long.
Everything stays on your computer only and is sent nowhere — not to the developers, not to anyone else.
The coach goes online only for updates — to GitHub, without your data.

## What the extension sees

- **The site name in the active tab**, for example `www.youtube.com`, — when you switch a tab or window, open another address in a tab, lock the screen or come back, and once a minute.
  The extension sees the page address but takes only the site name from it: the address, title and text of the page are not stored or sent.
- **Whether the screen is locked and the browser is in focus** — so as not to count time when you are away from the computer.

In incognito mode and on the browser's internal pages the extension records nothing.
The extension is embedded in every page only to show its windows there; it does not read page content.

## What is stored

| What | Why | Where |
|---|---|---|
| Your answers about sites: "Useful", "Distracting", "Don't track" | so as not to ask again | data folder |
| Time on useful and distracting sites: the site, when you started and finished | daily report | data folder |
| The name of the last site, until the browser is closed | not to send the same switch twice | browser |
| Unsent events: site name and time, up to 7 days | if the AI Coach local server is not running yet, time is not lost | browser |
| Copies of the site list and reports for the last 7 opened days | the coach page works even when the local server is not running | browser |
| A random browser number and an event counter | the same time is not counted twice | browser and data folder |
| The local server address and its access key | other sites cannot read or change your data | browser and data folder |
| The local server error log | to find out what broke if something breaks; no sites or time in it | data folder |
| When the update was checked and which version is out | to show "Update" | browser |
| The downloaded update installer | to open it with the "Update" button | data folder, until the next update |

On sites you have not marked yet or marked "Don't track", time is not recorded.

Data folder:

| System | Where |
|---|---|
| macOS | `~/Library/Application Support/ai-coach` |
| Windows | `%LOCALAPPDATA%\ai-coach` |
| Linux | `$XDG_DATA_HOME/ai-coach`, usually `~/.local/share/ai-coach` |

## Where data goes

Nowhere.
The extension talks to the AI Coach local server on the same computer (address `127.0.0.1`; another one can be set by hand in "Settings") and to the program that starts this server.

Outside — only for updates, to GitHub, to the public repository [Intention-man/ai-coach-releases](https://github.com/Intention-man/ai-coach-releases):

- the extension downloads the file with the latest version number (`latest.json`) when the browser starts, every 6 hours and when the coach page opens;
- with the "Update" button the program downloads the new installer from the same place.

These requests contain none of your sites, time or answers; GitHub sees, as with any download, your connection address and the request time.
There are no ads and no analytics.
If this changes — for example, if the coach needs an AI model on the internet — this description changes first.

## How to stop and delete

- A site: in the "Sites" section choose "Don't track" — tracking stops, the time already collected stays.
- The program and the extension — by the [guide](https://github.com/Intention-man/ai-coach-releases#uninstall); the collected data stays in the data folder.
- The collected data — delete the data folder; the browser erases its copies by itself when you remove the extension.
