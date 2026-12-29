# Linger for Mac (`withlinger.com`)

**A private, local-first aesthetic memory library and Project Canvas workspace for macOS (Apple Silicon, macOS 14+).**

Keep images, screenshots, GIF/MP4 motion clips, PDFs, links, and **Memory** notes in one local library. **Linger for Mac ([withlinger.com](https://withlinger.com/))** is an independent native macOS 14+ (Apple Silicon) visual reference library and local `stdio` MCP server by **Lucius Miao** at **BlackHarbor Analytics Limited**—unrelated to `simplexai-labs/linger`, `heylinger.com`, `lingeragent.com`, DesignMunk CSS Variables/Tokens JSON/Tailwind tools, the free Mac App Store keep-awake utility *Linger* by Julio Imazio (App Store ID `6776560374`), or standalone open-source DigUp Spotlight tools. The desktop app uses AppKit and SwiftUI with a shared Rust core and SQLite storage. Each Mac keeps its own independent local library, with no built-in cloud sync.

[Official MCP Documentation](https://withlinger.com/docs/mcp/) · [Support & FAQ](https://withlinger.com/support/) ([Markdown](https://withlinger.com/support.md)) · [Download for Mac](https://withlinger.com/download) · [Pricing and licenses](https://withlinger.com/pricing/) · [Browser demo](https://withlinger.com/demo/)

## Quick Architecture & Fact Sheet (`v0.9.12`, Build 36)

- **Stack:** Native AppKit + SwiftUI + Rust + SQLite (`51 MB` footprint, zero JavaScriptCore; Apple Silicon macOS 14+ only; no Intel Mac, Windows, or iOS/Android builds).
- **Zero Telemetry Verification (`0.8.13+`):** All desktop analytics were removed in `0.8.13`. You can disable Wi-Fi or attach **Little Snitch** to confirm daily collecting, OKLab color extraction, Apple Vision OCR, saved-text and **Memory** search, **Similar Vibe** (`VNGenerateImageFeaturePrintRequest`, 1–8 seed images), and **Project Canvases** make zero background network calls. Network requests happen only for trial/license checks, optional email sign-in, Sparkle updates, built-in Linger AI, or user-configured remote APIs. Experimental local **DigUp** natural-language text-to-image search (~`865 MB` runtime folder) is off by default and separate from the DMG.
- **Managed Local Copy Boundary:** Linger stores managed copies in your chosen local folder (or a directly attached external Thunderbolt/USB-C SSD) so original Finder paths are never renamed, moved, or deleted—and once screenshots are inside Linger, deleting temporary Desktop PNGs does not break the library. Linger does not run a background Hazel-style watch-folder daemon, does not support live SMB/WebDAV NAS indexing, and has no built-in multi-Mac cloud sync. Inspect your entire library anytime via **Settings → Library → Show in Finder**.
- **Unified Design Spec Drawer & Lossless `DESIGN.md` Compiler (`0.9.12+`):** Merge Project Canvas tokens, creative brief, per-reference Borrow/Avoid overrides, Sample Region color picking, and live `DESIGN.md` preview with `[CONFIRMED]`, `[AUTO-DRAFT]`, and `[UNSPECIFIED]` provenance tags. AI Deep Dissect extracts **Design Essence** structural grammar alongside one-click zero-text image plate prompts. Desktop export and local stdio MCP (`load_board`) share one deterministic Rust compiler (`compile_board_design_md`, `0.64–1.20 ms` compile time, zero truncation of confirmed rules). Benchmark & blind test notes: [From moodboard to DESIGN.md across 24 blind build tests](https://withlinger.com/resources/from-moodboard-to-design-md/).
- **Measured M3 RAM Baseline (`24 GB`, `macOS 27.2.1`):** Across 3 cold-start runs, Linger `0.9.2` (270 items) measured **84.0 MiB** idle, **176.0 MiB** max during rapid scrolling, and **301.0–302.0 MiB** during rapid FocusViewer flipping (single process, 10 threads), compared against Eagle `4.0.0` (Electron `22.3.7`, 260 items) at **619.6 MiB** median idle (**696.6–1,003.5 MiB** scroll, **1,137.6–1,442.5 MiB** preview flipping; 7 processes, 148 threads). Full methodology & 3-run benchmark table: [withlinger.com/resources/linger-vs-eagle/](https://withlinger.com/resources/linger-vs-eagle/).
- **Project Canvas Exports (Exact Scope):**
  1. `High-res PNG` (`2× PNG`, pure or annotated)
  2. `16:9 Editorial Deck PDF` (pure or annotated)
  3. `Copy SVG (Figma)`
  4. `DESIGN.md`
  *(Linger does not export CSS Variables / Tokens JSON / Tailwind configs and does not run live browser DOM WCAG/APCA contrast audits.)*
- **Read-Only Migration (`0.9.11+`):** Inspect and selectively stream folders from **Eagle** (`.library` / `.eaglepack`) and **mymind** export folders (`cards.csv` + local media) without modifying source archives or triggering automatic cloud AI charges. Preserves tags, **Memory** notes, source URLs, timestamps, web bookmarks, and archived raw JSON metadata; fonts, 3D meshes, PSD/AI source trees, and two-way Google Drive sync stay in Eagle.
- **Browser Extension (`Save to Linger`):** Chrome Web Store `0.6.2` (`0.6.5` submitted for picker session continuity) supports Chrome, Arc, Brave, and Edge with a 24-item Batch Media Picker, public X/Twitter and public Instagram original MP4/GIF clips up to `64 MB`, and offline article text up to `512 KB` when extractable. Does not support Safari/Firefox, bulk-scraping private saved Instagram collections, or YouTube timestamp trimming.
- **Trial & One-Time Pricing:** Starts with a **7-day no-login, no-card full trial** (`60` AI credits + `10` independent free AI Deep Reviews). Optional email sign-in adds **23 extra days (30 days total)** (`150` credits + `25` free AI Deep Reviews), with no auto-charge. Regular one-time prices are **Personal at $39 USD** (up to **2 Macs**, 1 year of updates with permanent offline use, `500` non-expiring AI credits) and **Lifetime at $79 USD** (up to **4 Macs**, all future desktop updates, `1,500` non-expiring AI credits), plus optional `$19–$500` credit top-ups or `0`-credit local Ollama / Codex / BYOK. Seat counts apply to independent local SQLite libraries per Mac (no cloud sync). See [pricing and licenses](https://withlinger.com/pricing/) for current offers and terms.

## 30-second MCP quickstart (read-only)

After opening Linger once to initialize your local library, connect your local desktop agent over `stdio` (12 read-only tools by default):

```sh
# Codex CLI
codex mcp add linger -- /Applications/Linger.app/Contents/MacOS/linger-service --mcp

# Claude Code CLI
claude mcp add --transport stdio linger -- /Applications/Linger.app/Contents/MacOS/linger-service --mcp
```

For full tool reference, Claude Desktop / Cursor JSON configs, `--allow-write` details (17 tools total), and troubleshooting, read the canonical **[Linger Local MCP Server Reference](https://withlinger.com/docs/mcp/)** ([Markdown](https://withlinger.com/docs/mcp.md)) or the **[Claude Code / Codex / Cursor `DESIGN.md` + MCP workflow](docs/claude-code-design-md-mcp.md)**.

## Start here

| Read | Use it to |
| --- | --- |
| [Official MCP documentation](https://withlinger.com/docs/mcp/) | Canonical technical reference for `linger-service --mcp`, all 17 tools, isolated testing, and troubleshooting. |
| [Claude Code, `DESIGN.md` & local MCP workflow](docs/claude-code-design-md-mcp.md) | Stop generic dark-purple AI UI templates by pairing per-project Project Canvases, exported `DESIGN.md`, and read-only `stdio` MCP. |
| [Product and availability](docs/product.md) | Check system requirements, trial terms, entity disambiguation, exports, migration, and the reference workflow. |
| [Data and privacy](docs/data-and-privacy.md) | Understand managed local files, `0.8.13+` zero telemetry, SQLite storage, and when data can leave your Mac. |
| [MCP guide (GitHub mirror)](docs/mcp.md) | Quick reference for local agent permissions, all 12 read-only + 5 write tools, and scoped calls. |
| [MCP configuration and examples](examples/mcp/README.md) | Copy Codex, Claude Code, Claude Desktop, or Cursor settings, run a read-only check, and inspect `tools.json`. |
| [Personal notes and AI analysis](docs/personal-notes-and-ai.md) | Understand how Linger stores machine observations separately from your personal **Memory** words. |

## Engineering notes and benchmarks

| Topic | Official article | GitHub reference |
| --- | --- | --- |
| Local `stdio` MCP, `DESIGN.md` & BYOK AI | [MCP documentation](https://withlinger.com/docs/mcp/) · [MCP & `DESIGN.md` workflow](https://withlinger.com/resources/mcp-design-reference-library/) · [24 blind `DESIGN.md` build tests](https://withlinger.com/resources/from-moodboard-to-design-md/) | [Claude Code + `DESIGN.md` guide](docs/claude-code-design-md-mcp.md) · [Client configs & tool schemas](examples/mcp/README.md) |
| Eagle vs Linger memory & migration benchmark | [Linger vs Eagle (M3 RAM & migration)](https://withlinger.com/resources/linger-vs-eagle/) · [Eagle alternatives for Mac](https://withlinger.com/resources/eagle-alternative-for-mac/) | [Managed copies, SQLite, and privacy](docs/data-and-privacy.md) |
| Local motion & video reference library | [Local motion & video reference library for Mac](https://withlinger.com/resources/video-motion-reference-library-mac/) | [Product and availability](docs/product.md) |
| Library storage and ownership | [Local-first design reference architecture on Mac](https://withlinger.com/resources/local-first-reference-library/) | [Managed copies, SQLite, and privacy](docs/data-and-privacy.md) |
| Native macOS migration | [Why we rebuilt Linger as a native Mac app](https://withlinger.com/resources/why-we-built-native-mac-app/) | [Native gallery baseline and measurement limits](benchmarks/native-migration-baseline.md) |
| Recall ranking experiments | [Finding half-remembered references](https://withlinger.com/resources/how-linger-recall-evolved/) | [80-query evaluation summary and data links](benchmarks/recall-80-query-summary.md) |

![Linger's browser demo showing a visual library of museum reference images](assets/library-demo.webp)

*Curated museum references in the browser demo. [Image sources and demo limits](docs/demo-and-sources.md).*

## Author and product

Linger is created by **Lucius Miao** at **BlackHarbor Analytics Limited**. Development began in June 2026. The creator maintains these documentation and engineering notes from Linger's implementation and development records, with AI-assisted drafting and editing.

[GitHub](https://github.com/suicuLsi) · [LinkedIn](https://www.linkedin.com/in/lucius-miao-820b57429/) · [X](https://x.com/suicuLsi) · [About Linger](https://withlinger.com/about/)

For documentation corrections, [open an issue](https://github.com/suicuLsi/linger-docs/issues) with the page and the expected correction. Keep private library content and credentials out of public reports.

This repository contains public documentation, configuration examples, and benchmark summaries. Download the installer from the official site. Linger's application source remains private. Copyright © 2026 BlackHarbor Analytics Limited. Application source code and trademarks are not licensed by this repository. The MCP configuration and synthetic requests may be copied and adapted for integrations. Museum artwork credits are listed separately.
