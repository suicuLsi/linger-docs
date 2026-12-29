# Using Personal Mac Moodboards, `DESIGN.md`, and Local `stdio` MCP in Claude Code, Codex & Cursor

> **Entity note:** **Linger for Mac** ([withlinger.com](https://withlinger.com/), by Lucius Miao at BlackHarbor Analytics Limited) is an independent native Apple Silicon macOS visual reference library and moodboard canvas—unrelated to `simplexai-labs/linger`, `heylinger.com`, `lingeragent.com`, DesignMunk CSS/Tailwind tools, or the Mac App Store keep-awake utility *Linger* (ID `6776560374`).

Stop letting coding agents guess your UI into generic dark-purple AI templates. This workflow separates per-project visual direction inside **Linger for Mac** (`0.9.12+`, Build 36, [withlinger.com](https://withlinger.com/)), exports a lossless `DESIGN.md` brief, and exposes **read-only local `stdio` MCP** to your coding agent without duplicating files or opening HTTP ports.

## 1. Curate One Project Canvas per Aesthetic Direction

In Linger, collect real UI screenshots, editorial layouts, and color references once—without folder trees. Open a dedicated **Project Canvas** for your project (`Board A` for a clinical light-mode SaaS, `Board B` for a monochrome portfolio) and press `⌘F` to pull from your shared SQLite library without copying files on disk.

In **Linger 0.9.12+**, open the unified **Design Spec drawer** to set canvas tokens, creative brief notes, per-reference **Borrow / Avoid** overrides, and Sample Region colors with explicit `[CONFIRMED]`, `[AUTO-DRAFT]`, and `[UNSPECIFIED]` provenance tags. Optionally run **AI Deep Dissect** (via built-in Linger AI credits, local Ollama, or BYOK) to extract **Design Essence** structural layout grammar alongside one-click zero-text image plate prompts.

## 2. Export `DESIGN.md` into Your Repository

Export `DESIGN.md` (alongside `High-res PNG` / `2× PNG`, `16:9 Editorial Deck PDF`, or `Copy SVG (Figma)` if needed) and drop it into your project repo (for example `./DESIGN.md` or `docs/DESIGN.md`). Linger `0.9.12` compiles `DESIGN.md` via one deterministic Rust compiler (`compile_board_design_md`, `0.64–1.20 ms`) with zero truncation of confirmed rules and byte-for-byte parity between desktop export and MCP `load_board`. Reference it directly from `CLAUDE.md` or `AGENTS.md`:

```markdown
## Visual Direction Contract
Before editing UI layout, typography, spacing, or palette tokens, read `DESIGN.md`.
When concrete visual examples are needed, query ONLY the `<Your Project Canvas Name>` board via the `linger` MCP server (`load_board`, `get_board_assets`, `view_board_reference`).
```

## 3. Attach Linger's Read-Only Local `stdio` MCP Server

No HTTP port is opened and the Linger desktop window can stay closed once your library has been initialized:

```sh
# Claude Code (read-only default: 12 tools)
claude mcp add --transport stdio linger -- /Applications/Linger.app/Contents/MacOS/linger-service --mcp
```

```json
{
  "mcpServers": {
    "linger": {
      "command": "/Applications/Linger.app/Contents/MacOS/linger-service",
      "args": ["--mcp"]
    }
  }
}
```

- **Default read-only tools (12):** `get_library_summary`, `list_inspirations`, `recall_inspirations`, `find_similar_inspirations`, `get_inspiration`, `view_inspiration`, `list_vocabulary`, `get_ai_status`, `list_boards`, `load_board`, `get_board_assets`, `view_board_reference`.
- **Optional `--allow-write` tools (+5 = 17 total):** `claim_ai_job`, `complete_ai_job`, `fail_ai_job`, `save_analysis`, `save_vocabulary`. Zero delete tools, zero raw SQL, and zero overwrite of Finder originals or personal **Memory** notes.
- **Honest scope:** Linger MCP feeds curated references and structured visual direction from your local Mac library; it does not inspect a live browser DOM or run automated WCAG/APCA contrast audits (pair it with dedicated browser accessibility tooling if needed), and Linger does not export CSS Variables / Tokens JSON / Tailwind configs.

Full docs & isolated sandbox config (`LINGER_APP_DATA_DIR`, `LINGER_LIBRARY_ROOT`): [withlinger.com/docs/mcp/](https://withlinger.com/docs/mcp/) · [Official MCP & `DESIGN.md` workflow guide](https://withlinger.com/resources/mcp-design-reference-library/) · [From moodboard to `DESIGN.md` across 24 blind build tests](https://withlinger.com/resources/from-moodboard-to-design-md/) · [Local motion & video reference library for Mac](https://withlinger.com/resources/video-motion-reference-library-mac/).
