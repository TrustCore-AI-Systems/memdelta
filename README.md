# MemDelta

**See which programs gained or released memory between two snapshots.**

Paste two process lists from Windows or Linux. MemDelta groups processes by name, totals their memory use, and sorts the results by change. Everything runs in a single HTML file on your device.

**[Download MemDelta.html](https://github.com/TrustCore-AI-Systems/memdelta/raw/refs/heads/main/MemDelta.html)** · [View source](./MemDelta.html) · [Quick start](#quick-start)

Version **0.1.0** · Finnish interface · Works offline · No installation

## Try a small comparison

Suppose you open a browser tab and close your editor. Paste these two Linux snapshots into the corresponding fields.

**Ennen** (before)

```text
131072 browser
65536 browser
98304 editor
```

**Jälkeen** (after)

```text
131072 browser
65536 browser
131072 browser
```

| Process | Instances | Before | After | Change |
| --- | ---: | ---: | ---: | ---: |
| browser | 2 → 3 | 192 MiB | 320 MiB | +128 MiB |
| editor | 1 → 0 | 96 MiB | 0 MiB | −96 MiB |

The net increase is only **32 MiB**. The per-program view shows that the browser grew by four times that amount.

## Quick start

1. Download [MemDelta.html](./MemDelta.html) and open it in a modern browser. If GitHub shows the source, click **Download raw file**.
2. Click **Tyhjennä** to clear the demo.
3. Run the command for your system and paste the output into **Ennen**.
4. Perform the action you want to measure. Run the same command again on the same machine and paste the new output into **Jälkeen**.
5. Look at **Suurin kasvu** for the biggest increases. Use **Tallenna CSV** to save the results.

### Windows · Command Prompt

```bat
tasklist /FO CSV /NH
```

### Linux · Terminal

```sh
ps -eo rss=,comm=
```

You can also use **Avaa tiedosto** to load either snapshot from a text file up to 2 MiB. Check the warning above the results for skipped rows.

## Reading the results

| Control | What it does |
| --- | --- |
| **Hae prosessia** | Filter by part of a process name. |
| **Suurin kasvu** | Show the largest increases first. |
| **Suurin lasku** | Show the largest decreases first. |
| **Suurin nyt** | Sort by memory use in the second snapshot. |
| **Tallenna CSV** | Export every matching row in the current sort order. Memory values are in KiB. |

The preview shows up to 250 matches. Clear the search before exporting if you want every process. The totals at the top always cover the full parsed snapshots.

MemDelta compares names rather than individual process IDs. Windows working sets and Linux RSS can count shared pages more than once. Two snapshots can show where to investigate, but they cannot establish a memory leak or measure total physical RAM usage.

## Privacy and support

MemDelta reads only the text you paste or select. The app makes no network requests and does not monitor running processes. Review process names before sharing an export.

If MemDelta helped you track down a memory spike, you can support development here.

<a href="https://buymeacoffee.com/fastlanedev"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" width="188"></a>

Built by [TrustCore AI Systems Oy](https://trustcore.fi/).
