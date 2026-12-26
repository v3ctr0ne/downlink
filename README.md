<div align="center">

<img src="icon.png" alt="Downlink icon" width="96" height="96">

# Downlink

**Your downloads shouldn't die just because your Wi-Fi blinked.**

A silent, set-and-forget Chrome extension that automatically resumes downloads broken by network drops.

![Downlink hero](hero.png)

</div>

---

> **Heads up:** Downlink is young and actively evolving. A full rewrite (with a popup, settings and notifications) is planned. See the [Roadmap](#roadmap). Bug reports are very welcome.

<!-- VERIFY: delete or adjust this notice once the rewrite lands -->

## Why does this exist?

You know the feeling. A 4 GB download is at 97%, your connection hiccups for three seconds, and the browser gives up with a red "Failed - Network error". You click retry, nothing happens, and now you're starting over.

Downlink watches your downloads in the background and, when one is interrupted by a network problem, it quietly tells Chrome to pick it back up. No popup, no clicking, no babysitting.

## What it does

- **Resumes interrupted downloads automatically** when the failure looks like a network problem.
- **Runs silently.** There's no popup and nothing to configure. Install it and forget it.
- **Tries up to 4 times** to resume the same download. <!-- VERIFY: matches the retry cap in background.js -->
- **After the 4th attempt, starts the download again from the beginning** instead of leaving you with a dead download. <!-- VERIFY: confirm background.js actually does this and how (same URL via chrome.downloads.download?) -->

## Why only 4 attempts?

Chrome limits how many times an interrupted download can be resumed automatically, and Downlink works within that limit instead of fighting it. Once the resume attempts are used up, the extension falls back to restarting the download. <!-- VERIFY: wording of the fallback -->

## Install

Downlink isn't on the Chrome Web Store yet, so for now you load it manually. It takes about a minute.

### 1. Get the code

```bash
git clone https://github.com/v3ctr0ne/downlink.git
```

Or click **Code → Download ZIP** on GitHub and unzip it somewhere you won't delete it by accident (Chrome reads the extension from that folder).

### 2. Load it into Chrome

1. Open `chrome://extensions` in your address bar.
2. Switch on **Developer mode** (top-right).
3. Click **Load unpacked**.
4. Select the `downlink` folder, the one that contains `manifest.json`.
5. Done. Downlink now runs in the background.

Because it has no popup, you won't see a window. To pin or manage it, use the puzzle-piece icon in Chrome's toolbar.

### 3. Check that it works

1. Start a large download.
2. Turn off your Wi-Fi (or unplug ethernet) for a few seconds mid-download.
3. Turn the network back on.
4. Watch the download in `chrome://downloads`. It should continue on its own.

If you want to see what Downlink is doing, open `chrome://extensions`, find Downlink, and click **service worker** (or **Inspect views**) to open its console. <!-- VERIFY: only useful if background.js logs something -->

## Permissions

Downlink asks for as little as possible.

| Permission | Why it's needed |
|---|---|
| `downloads` | To see when a download is interrupted and to resume it |

<!-- VERIFY: compare against manifest.json "permissions" and "host_permissions" and update this table to match exactly -->

Downlink does not collect, store or send any data about you or your downloads. <!-- VERIFY: true only if the code makes no network requests and keeps no external logs -->

## Project layout

```
downlink/
├── background.js    # the whole extension logic lives here
├── manifest.json    # extension manifest and permissions
├── package.json     # project metadata
├── icons/           # extension icons
├── icon.png         # logo used in this README
├── hero.png         # banner image
└── README.md
```

<!-- VERIFY: add a one-line description for each function in background.js once reviewed -->

## Known limitations

Being upfront about what Downlink can't do:

- **It can only resume what the server allows.** If the server doesn't support resuming partial downloads, Chrome can't continue them, so Downlink falls back to restarting.
- **Restarting isn't always possible.** Links that expire, need a login or are one-time (signed URLs, some file hosts) may not work a second time.
- **Not every failure should be retried.** Errors like "disk full," "blocked by policy" or "you cancelled it" can't be fixed by retrying. <!-- VERIFY: confirm which error types background.js reacts to -->
- **No visibility yet.** With no popup or notifications, you can't see retry counts or a final failure message. That's the main thing the next version fixes.

## Roadmap

The plan is to turn Downlink from a tiny script into a proper, polished extension:

- [ ] Rebuild on [WXT](https://wxt.dev) with TypeScript
- [ ] A clean popup showing active, resumed and failed downloads
- [ ] Settings: retry count, backoff, per-site rules
- [ ] A notification when a download has failed for good
- [ ] Smarter retries based on the actual error type
- [ ] A safety check before restarting a download from scratch
- [ ] Automated tests, including a test server that drops connections on purpose
- [ ] Firefox and Edge support
- [ ] Chrome Web Store release

Have an idea? [Open an issue](https://github.com/v3ctr0ne/downlink/issues).

## Contributing

Contributions are always welcome, and so are bug reports, especially ones with steps to reproduce.

1. Fork the repo and create a branch (`git checkout -b fix/my-fix`).
2. Make your change and test it by loading the extension unpacked (see [Install](#install)).
3. Open a pull request describing what changed and why.

If you're unsure whether an idea fits, open an issue first and we'll talk it through.

## Reporting a bug

Please include:

- Your Chrome version (`chrome://version`)
- Your operating system
- What kind of file or site the download came from
- What happened vs. what you expected
- Anything from the extension's service worker console

## License

<!-- VERIFY: no LICENSE file is visible in the repo. Add one (MIT is a common choice for extensions) and name it here. -->

## Acknowledgements

Built with curiosity, plus plenty of reading of the [Chrome downloads API docs](https://developer.chrome.com/docs/extensions/reference/api/downloads) and [MDN's WebExtensions docs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions).
