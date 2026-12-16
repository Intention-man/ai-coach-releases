# What data AI Coach collects

<!-- Privacy policy. The release script (scripts/release-helper.py) copies it to PRIVACY.md of the public releases
repo, so links are absolute. -->

In short: the coach remembers which sites you spent time on and for how long.
Everything stays on your computer, except one thing you start yourself: a day summary by an AI model (see "Where data goes").
Nothing else is sent — not to the developers, not to anyone else.
The coach also goes online for updates — to GitHub, without your data.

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
| The text of a day summary and the sites it was built from, one summary per day | to show the summary again | data folder |
| When the coach pause and each site's snooze end | to stay silent until then; a snooze is deleted with its site, the pause is not your data and stays | data folder; the pause end also in the browser, for the "II" on the icon |
| A copy of all of the above, made when an update changes how data is stored, or the old data if it could not be converted (then the coach starts over) | to bring the data back if the update went wrong | data folder, 7 days; deleting a site, its history or all data deletes the copies at once |
| The local server error log | to find out what broke if something breaks; no sites or time in it | data folder |
| When the update was checked and which version is out | to show "Update" | browser |
| Cat animation on or off, which one is next | to play the animation you chose, a different one each time | browser |
| The downloaded update installer | to open it with the "Update" button | data folder, until the next update |

On sites you have not marked yet or marked "Don't track", time is not recorded.

Data folder:

| System | Where |
|---|---|
| macOS | `~/Library/Application Support/ai-coach` |
| Windows | `%LOCALAPPDATA%\ai-coach` |
| Linux | `$XDG_DATA_HOME/ai-coach`, usually `~/.local/share/ai-coach` |

## Where data goes

Nowhere on its own.
The extension talks to the AI Coach local server on the same computer (address `127.0.0.1`; another one can be set by hand in "Settings") and to the program that starts this server.

Only when you run a day summary yourself (the `coach-summary` command; nothing is sent automatically):

- the local server sends the AI service (address `COACH_AI_URL`, on this computer by default) the date, the day's totals (tracked, useful and distracting time, switches, longest focus) and the name, category and time of up to 10 longest sites; no page addresses, titles, page text or visit times;
- the AI service builds a request from them and sends it to the model provider, DeepSeek (`api.deepseek.com`); the provider sees this request and your connection address, and how long it keeps requests is set by its terms;
- the AI service keeps only call numbers (tokens, cost, time), not the request or the answer.

Outside — for updates, to GitHub, to the public repository [Intention-man/ai-coach-releases](https://github.com/Intention-man/ai-coach-releases):

- the extension downloads the file with the latest version number (`latest.json`) when the browser starts, every 6 hours and when the coach page opens;
- with the "Update" button the program downloads the new installer from the same place.

The browser itself installs and updates the extension from the Chrome Web Store, as with any extension from there.

These requests contain none of your sites, time or answers; GitHub sees, as with any download, your connection address and the request time.
There are no ads and no analytics. If this changes, this description changes first.

## How to stop and delete

- A site: in the "Sites" section choose "Don't track" — tracking stops, the time already collected stays.
- What was collected about a site: in "Sites" open the site and press "Delete collected data"; its category stays.
- All collected data: "Settings", block "Data", menu "⋯" → "Delete all data…"; history and site categories go, settings stay.
- Day summaries: deleting a site or its history deletes the summaries built from facts that named it; deleting all data deletes all summaries.
  What was already sent to the model provider stays under its terms.
- The program and the extension — by the [guide](https://github.com/Intention-man/ai-coach-releases#uninstall); the collected data stays in the data folder.
- The collected data — delete the data folder; the browser erases its copies by itself when you remove the extension.
