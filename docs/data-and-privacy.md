# Data and privacy

Linger is a native Mac app with an AppKit and SwiftUI interface and a shared Rust core (`51 MB` footprint, zero JavaScriptCore). It keeps your reference library on your Mac. See [product and availability](product.md) for the supported Macs, public download, and trial.

## Zero desktop telemetry (`0.8.13+`)

All desktop analytics and telemetry were completely removed in **Linger 0.8.13**. You can turn off Wi-Fi or inspect traffic with **Little Snitch** to verify that everyday collecting, OKLab color extraction, Apple Vision OCR, saved-text and **Memory** search, **Similar Vibe** (`VNGenerateImageFeaturePrintRequest`), and **Project Canvases** make zero background network calls. Network requests happen only when you run trial/license checks, optional email sign-in, Sparkle update checks, built-in Linger AI, or external model endpoints you explicitly configure.

## Your local library

Linger stores library records locally in SQLite and saves managed copies inside the local folder you choose (or a directly attached external Thunderbolt/USB-C SSD). It leaves original files in Finder untouched—never renaming, moving, or deleting external originals—so once screenshots are imported into Linger, deleting temporary Desktop PNGs does not break your library. **Memory** notes, tags, source links, and project canvases are saved locally. Inspect or back up your entire library anytime via **Settings → Library → Show in Finder**.

Each Mac has a separate, independent local library: Linger has no built-in cloud sync, does not run a Hazel-style background watch-folder daemon, and does not support live SMB/WebDAV NAS indexing. Do not place an actively running SQLite library folder inside iCloud Drive or Dropbox for multi-Mac sync.

Moving an item to the library's trash is recoverable. Permanently removing it removes the managed copy, preview, and record inside Linger while leaving any original file outside the library untouched.

## Personal words and machine observations

Linger stores personal **Memory** notes and tags separately from machine analysis. An analysis update appends a revision. User corrections to machine tags are preserved separately from generated analysis.

An aesthetic vocabulary entry is a suggestion with supporting references. Read the [design note](personal-notes-and-ai.md) for how Linger distinguishes suggestions from a user's stated preferences.

## When content can leave the device

Core browsing, OKLab palettes, Apple Vision OCR, saved-text search, and built-in Apple Vision **Similar Vibe** run strictly on-device. Optional **DigUp** natural-language text-to-image search (~`865 MB` runtime folder) also runs locally when separately configured and is off by default. AI processing is optional and starts disabled. When you enable built-in Linger AI, an external model API, Codex, or an external MCP agent, text and previews needed for the task may be sent to that client or model provider. Its account, retention, and data-use terms apply. The client connects to Linger over local `stdio` and can use a local (Ollama) or remote model for inference.

The [MCP server](https://withlinger.com/docs/mcp/) defaults to **12 read-only tools** (expanding to **17 tools** with `--allow-write`). Reading can expose the retrieved text or preview to the connected client, so request only the items needed for the task (for example, scoped to one Project Canvas via `load_board` / `get_board_assets` / `view_board_reference`). The server provides a defined set of tools without arbitrary filesystem access, raw SQL, or delete operations.

Linger stores BYOK API credentials in the macOS Keychain. Library files and previews use separate local storage.

## Accounts and licensing

A 7-day full trial begins when you open Linger, with no sign-in required. Optional email sign-in (which adds 23 extra trial days for 30 days total), activation codes, and license management use online services separate from library storage. Offline use relies on an active local trial or cached entitlement. Signing out clears the local session while retaining the library files. After a trial expires, existing content remains available for browsing, basic search, and **Show in Finder** export. See [desktop trial and license data](https://withlinger.com/privacy/) and [pricing and licenses](https://withlinger.com/pricing/).

## Public examples

The MCP requests in this repository use fictional IDs and descriptions. The [demo screenshot](demo-and-sources.md) shows 32 curated sample reference items. The benchmark pages publish aggregate measurements and link to the official anonymized Recall ranks and [3-run M3 RAM comparison](https://withlinger.com/resources/linger-vs-eagle/).
