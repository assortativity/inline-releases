# Inline

Inline is a PDF reading companion for Mac. Read papers from Zotero or a folder of PDFs, select a passage, and have Claude define it, explain it, trace it to its reference, or answer questions with the whole paper as context. Highlights and notes are saved as Markdown and can sync to Notion.

This repository only hosts the installers.

## Download

Get the latest version from the [Releases page](https://github.com/assortativity/inline-releases/releases/latest), under "Assets":

- **Inline-AppleSilicon.dmg** for Macs with an Apple chip (M1, M2, M3, M4 and later)
- **Inline-Intel.dmg** for Macs with an Intel processor

Not sure which? Apple menu → **About This Mac**: "Chip: Apple M…" means Apple Silicon, "Processor: Intel" means Intel. You need macOS 13.5 (Ventura) or newer.

## Install

1. Open the `.dmg` and drag **Inline** onto **Applications**. Open it from Applications, not from the disk image.
2. The first time, macOS blocks it because it isn't from the App Store. Click **Done**, then open **System Settings → Privacy & Security**, find *"Inline" was blocked* and click **Open Anyway**. Open Inline again.
3. A short setup asks how to connect to Claude, where your papers are, and (optionally) which Notion page to sync to.

If **Open Anyway** doesn't appear, run this in Terminal and open Inline again:

```sh
xattr -dr com.apple.quarantine /Applications/Inline.app
```

## Updating

Inline tells you when a new version is out. Download it, drag it into Applications and choose **Replace**, then do **Open Anyway** once more. Your notes and settings stay.
