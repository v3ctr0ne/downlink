<div align="center">

<img src="icon.png" alt="Downlink icon" width="96" height="96">

# Downlink

**Your downloads shouldn't die just because your Wi-Fi blinked.**

A silent, set-and-forget Chrome extension that automatically resumes downloads broken by network drops.

![Downlink hero](hero.png)

</div>

---

> **Status:** v1.0.0, early and working. A full rewrite with a popup, settings and smarter retries is planned. See the [Roadmap](#roadmap). Bug reports are very welcome.

## Why does this exist?

You know the feeling. A 4 GB download is at 97%, your connection hiccups for a few seconds, and Chrome gives up with a red "Failed - Network error". You click retry, nothing happens, and now you're starting over.

Downlink watches your downloads in the background. When one is interrupted, it asks Chrome to pick it back up, waits a little between tries, and tells you if it couldn't save the download. No popup, no clicking, no babysitting.

## What it does

- **Resumes interrupted downloads automatically**, with no setup and no popup.
- **Retries up to 4 times** per interruption, with a short growing delay between tries.
- **Leaves cancelled downloads alone.** If you cancel, it stays cancelled.
- **Skips errors that retrying can't fix** (permissions, bad certificates, disk problems and similar). See [Which errors are retried](#which-errors-are-retried).
- **Notifies you when it gives up**, so a dead download never fails silently.
- **Picks up after a browser restart.** On startup it retries interrupted downloads that Chrome says it can resume.
- **Remembers its progress** across Chrome stopping and restarting its background worker.
- **Starts a fresh retry count** if a download is interrupted again after 2 quiet minutes.

## How it works

```mermaid
flowchart TD
    A["Download gets interrupted"] --> B{"Is the error permanent?"}
    B -- "Yes (cancelled, forbidden, disk error...)" --> X["Stop tracking it"]
    B -- "No" --> C{"Fewer than 4 resumes used?"}
    C -- "No" --> N["Show a notification: resume manually"]
    C -- "Yes" --> D["Wait for the retry delay"]
    D --> E{"Does Chrome say it can resume?"}
    E -- "No" --> N
    E -- "Yes" --> F["Call downloads.resume"]
    F -- "Interrupted again" --> A
    F -- "Download finishes" --> Z["Done: clear saved state"]
```

### Retry schedule

| Attempt | Wait before resuming |
|---|---|
| 1 | immediately |
| 2 | 1 second |
| 3 | 2 seconds |
| 4 | 4 seconds |
| after 4 | gives up and shows a notification |

The counter resets when a download is interrupted again after 2 quiet minutes, so a long download that drops twice in an hour gets a fresh set of attempts each time.

### Which errors are retried

Downlink retries any interruption **except** these:

| Not retried | Why |
|---|---|
| `USER_CANCELED` | You cancelled it on purpose |
| `SERVER_BAD_CONTENT` | The server doesn't have the file |
| `SERVER_UNAUTHORIZED`, `SERVER_FORBIDDEN` | You're not allowed to get this file |
| `SERVER_CERT_PROBLEM` | Insecure connection, retrying would be unsafe |
| Any `FILE_*` error | Disk or file problems (full disk, access denied, blocked, virus found...) |

Everything else, including `NETWORK_FAILED`, `NETWORK_TIMEOUT`, `NETWORK_DISCONNECTED` and `SERVER_FAILED`, is retried as long as Chrome reports that the download can be resumed.

## Install

Downlink isn't on the Chrome Web Store yet, so for now you load it manually. It takes about a minute.

### 1. Get the code

```bash
git clone https://github.com/v3ctr0ne/downlink.git
```

Or click **Code → Download ZIP** on GitHub and unzip it somewhere you won't delete by accident (Chrome reads the extension from that folder).

### 2. Load it into Chrome

1. Open `chrome://extensions`.
2. Switch on **Developer mode** (top-right).
3. Click **Load unpacked**.
4. Select the `downlink` folder, the one containing `manifest.json`.
5. Done. Downlink now runs in the background.

There is no popup, so you won't see a window. Use the puzzle-piece icon in Chrome's toolbar if you want to pin it.

### 3. Try it out

1. Start a large download.
2. Turn off your Wi-Fi for a **couple of seconds** mid-download, then turn it back on.
3. Watch the download in `chrome://downloads`. It should continue on its own.

> **Tip:** Right now all four attempts happen within a few seconds of each other. A very long outage will use them all up, and you'll get a notification asking you to resume manually. See [Known limitations](#known-limitations).

To peek at what Downlink is tracking, open `chrome://extensions`, click **service worker** under Downlink, and run this in the console:

```js
chrome.storage.local.get(null).then(console.log)
```

## Permissions

| Permission | Why it's needed |
|---|---|
| `downloads` | See when a download is interrupted and resume it |
| `storage` | Remember retry counts, since Chrome can stop the background worker at any time |
| `alarms` | Schedule the wait between retries |
| `notifications` | Tell you when a download couldn't be saved |

No host permissions are requested, so Downlink can't read any website. Its code makes no network requests, collects no data and sends nothing anywhere.

## Project layout

```
downlink/
├── background.js    # all the extension logic (service worker)
├── manifest.json    # Manifest V3 config and permissions
├── package.json     # project metadata
├── icons/           # toolbar/extension icons (16, 48, 128)
├── icon.png         # used in notifications and this README
├── hero.png         # banner image
└── README.md
```

### Inside `background.js`

| Piece | What it does |
|---|---|
| `MAX_RESUMES`, `RETRY_DELAYS_MS`, `RESET_AFTER_MS` | The retry limit, the wait schedule and the quiet period |
| `isPermanentError` | Decides whether an error is worth retrying |
| `scheduleResume` | Counts attempts, applies the schedule, or gives up |
| `resumeDownload` | Double-checks the download, then asks Chrome to resume it |
| `clearTracking` | Removes saved state and pending timers for a download |
| `notifyManualRetry` | Shows the "needs attention" notification |
| `downloads.onChanged` | Reacts to a download finishing or being interrupted |
| `downloads.onErased` | Cleans up when you delete a download |
| `alarms.onAlarm` | Wakes up when a retry delay ends |
| `runtime.onStartup` | Retries leftover interrupted downloads when Chrome starts |

Retry state lives in `chrome.storage.local` (key `download_<id>`) and timers in `chrome.alarms` (`downlink_resume_<id>`). Nothing important is kept only in memory.

## Known limitations

Honest list of what v1 doesn't do well yet:

- **It doesn't wait for the network.** Retries follow a fixed schedule, so a long outage can use up all four attempts in seconds. Smarter, network-aware retries are the top item on the roadmap.
- **It doesn't restart downloads.** After 4 attempts it only notifies you. Restarting from scratch is planned.
- **It retries "everything except a short block list."** An allow-list of known network errors would be safer, and it's planned.
- **Startup retries can revive old failures.** At browser start, it retries any interrupted, resumable download in your history, even one you ignored last week.
- **`FILE_TRANSIENT_ERROR` is treated as permanent** (all `FILE_*` errors are), even though it's described as a temporary problem.
- **Short delays may be longer than listed.** Chrome may enforce a minimum alarm delay for installed extensions, so timings in the table can stretch.
- **The notification title always says "Max limit hit,"** even when the real reason is that Chrome says the download can't be resumed.
- **No popup, settings or log yet.**

## Roadmap

- [ ] Wait for the network to return instead of burning attempts while offline
- [ ] Retry only a known list of transient errors (allow-list)
- [ ] Only revive recent downloads on startup
- [ ] Safe "restart from scratch" after the last attempt
- [ ] Clearer notifications that say why a download stopped
- [ ] Popup with active, resumed and failed downloads
- [ ] Settings: retry count, delays, per-site rules
- [ ] Rebuild on [WXT](https://wxt.dev) with TypeScript
- [ ] Automated tests, including a test server that drops connections on purpose
- [ ] Firefox and Edge support
- [ ] Chrome Web Store release

Have an idea? [Open an issue](https://github.com/v3ctr0ne/downlink/issues).

## Contributing

Contributions are always welcome, from bug reports to pull requests.

1. Fork the repo and create a branch (`git checkout -b fix/my-fix`).
2. Make your change and test it by loading the extension unpacked (see [Install](#install)).
3. Open a pull request describing what changed and why.

Not sure an idea fits? Open an issue first and we'll talk it through.

## Reporting a bug

Please include:

- Chrome version (`chrome://version`) and operating system
- What kind of site or file the download came from
- What happened vs. what you expected
- The output of the storage command from [Try it out](#3-try-it-out), if relevant

## License

No license has been chosen yet. Add a `LICENSE` file (MIT is a common choice for extensions) and name it here.

## Acknowledgements

Built with plenty of reading of the [Chrome downloads API docs](https://developer.chrome.com/docs/extensions/reference/api/downloads) and [MDN's WebExtensions docs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions).
