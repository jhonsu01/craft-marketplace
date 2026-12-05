<p align="center"><img src="plugins/designcraft-mcp-server/assets/icon.png" width="96" alt="Craft Bridges"></p>

<h1 align="center">Craft Bridges</h1>

<p align="center">
  <b>English</b> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

<p align="center">Codex plugin marketplace for the Craft MCP connectors: Claude-style bridges to the open-source Craft apps installed on your computer (Windows, macOS, Linux).</p>

---

## Plugins

| Plugin | What it does | Needs |
| --- | --- | --- |
| **DesignCraft Bridge** (`designcraft-mcp-server`) | Page layout, data merge, InDesign IDML, print-ready PDF/X, PNG, EPUB and HTML | [DesignCraft](https://github.com/storytold/designcraft) + Node.js ≥ 20 |
| **EffectCraft Bridge** (`effectcraft-mcp-server`) | Motion graphics, animated titles, effects on videos, templates; MP4, ProRes, WebM, GIF, Lottie | [EffectCraft](https://github.com/storytold/effectcraft) + Node.js ≥ 20 |
| **LightCraft Bridge** (`lightcraft-mcp-server`) | Raw development: auto tone, 114 sliders, presets, masks, HDR and panoramas; JPEG, TIFF, WebP, AVIF, DNG | [LightCraft](https://github.com/storytold/lightcraft) + Node.js ≥ 20 |
| **PhotoCraft Bridge** (`photocraft-mcp-server`) | Photo editing: resize, crop, adjustments, 122 filters, background removal, text and designs; PSD, PNG, JPEG, WebP | [PhotoCraft](https://github.com/storytold/photocraft) + Node.js ≥ 20 |
| **VectorCraft Bridge** (`vectorcraft-mcp-server`) | Vector art: image trace, designs from shapes, text and charts, recolor; SVG, PDF, AI, EPS, DXF, PNG | [VectorCraft](https://github.com/storytold/vectorcraft) + Node.js ≥ 20 |
| **PdfCraft Bridge** (`pdfcraft-mcp-server`) | PDF work: merge, split, pages, OCR, forms, signatures, redaction, passwords; to Word, HTML, images, PDF/A | [PdfCraft](https://github.com/storytold/pdfcraft) + Node.js ≥ 20 |
| **FilmCraft Bridge** (`filmcraft-mcp-server`) | Video editing: split, trim, effects, color looks, titles, speed, join with transitions; H.264, ProRes, GIF, OTIO | [FilmCraft](https://github.com/storytold/filmcraft) + Node.js ≥ 20 |
| **WordCraft Bridge** (`wordcraft-mcp-server`) | Word processing: documents from headings, lists, tables and images, find / replace, comments, tracked changes, mail merge; DOCX, PDF, ODT, RTF, Markdown, LaTeX | [WordCraft](https://github.com/storytold/wordcraft) + Node.js ≥ 20 |
| **SoundCraft Bridge** (`soundcraft-mcp-server`) | Music and audio: multitrack songs from audio files and synth or drum notes, effects, busses, mixdowns with LUFS, stems, MIDI, audio processing; WAV, AIFF, FLAC | [SoundCraft](https://github.com/storytold/soundcraft) + Node.js ≥ 20 |
| **DeckCraft Bridge** (`deckcraft-mcp-server`) | Presentations: slides with bullets, pictures, charts, tables and notes, themes, transitions, find and replace; PowerPoint pptx, pdf, slide images | [DeckCraft](https://github.com/storytold/deckcraft) + Node.js ≥ 20 |
| **GridCraft Bridge** (`gridcraft-mcp-server`) | Spreadsheets: sheets with live formulas, tables, formats, conditional formatting, charts and PivotTables, computed values; xlsx, csv, json, html, pdf | [GridCraft](https://github.com/storytold/gridcraft) + Node.js ≥ 20 |
| **FigCraft Bridge** (`figcraft-mcp-server`) | Interface design: frames with auto layout, text, shapes, components and instances, design review with fixes; PNG, JPG, SVG, PDF, WEBP, .figcraft | [FigCraft](https://github.com/storytold/figcraft) + Node.js ≥ 20 |
| **AniCraft Bridge** (`anicraft-mcp-server`) | 2D animation: shapes and text with eased keyframe tweens, Animate .fla files; GIF, MP4, WebM, APNG, WebP, HTML, Lottie, sprite sheets | [AniCraft](https://github.com/storytold/anicraft) + Node.js ≥ 20 |
| **TextureCraft Bridge** (`texturecraft-mcp-server`) | 3D texturing: fills, patterns, built-in materials, pictures and decals on your meshes, baked maps; textures for glTF, Unreal, Unity, Blender, Godot; glb, obj, usdz | [TextureCraft](https://github.com/storytold/texturecraft) + Node.js ≥ 20 |
| **MaterialCraft Bridge** (`materialcraft-mcp-server`) | PBR materials: from a photo or from values, Substance Designer .sbs packages cooked into texture maps, .mcmat, 3D renders | [MaterialCraft](https://github.com/storytold/materialcraft) + Node.js ≥ 20 |
| **MailCraft Bridge** (`mailcraft-mcp-server`) | Mail files: read and search mailboxes, .eml, .mbox and Outlook .pst, calendars and contacts, convert between formats, drafts as .eml; never sends | [MailCraft](https://github.com/UCSLabs/mailcraft) + Node.js ≥ 20 |
| **Parametric CAD Bridge** (`parametric-cad-mcp-server`) | Parametric 3D CAD with SolidCraft: parameters and features (boxes, holes, fillets, shells, sketches, patterns), edits by parameter; STEP, STL, 3MF, OBJ, GLB | [SolidCraft](https://github.com/tangency-labs/solidcraft) + Node.js ≥ 20 |

## Install in Codex

1. *Plugins → Add → Add marketplace*.
2. **Source:** `jhonsu01/craft-marketplace` · **Git reference:** `main` · leave *sparse paths* empty.
3. Click **Add marketplace**, open the **Craft Bridges** marketplace and install **DesignCraft Bridge**.

From the command line:

```bash
codex plugin marketplace add jhonsu01/craft-marketplace
```

```bash
codex plugin add designcraft-mcp-server@craft
```

```bash
codex plugin add effectcraft-mcp-server@craft
```

```bash
codex plugin add lightcraft-mcp-server@craft
```

```bash
codex plugin add photocraft-mcp-server@craft
```

```bash
codex plugin add vectorcraft-mcp-server@craft
```

```bash
codex plugin add pdfcraft-mcp-server@craft
```

```bash
codex plugin add filmcraft-mcp-server@craft
```

```bash
codex plugin add wordcraft-mcp-server@craft
```

```bash
codex plugin add soundcraft-mcp-server@craft
```

```bash
codex plugin add deckcraft-mcp-server@craft
```

```bash
codex plugin add gridcraft-mcp-server@craft
```

```bash
codex plugin add figcraft-mcp-server@craft
```

```bash
codex plugin add anicraft-mcp-server@craft
```

```bash
codex plugin add texturecraft-mcp-server@craft
```

```bash
codex plugin add materialcraft-mcp-server@craft
```

```bash
codex plugin add mailcraft-mcp-server@craft
```

```bash
codex plugin add parametric-cad-mcp-server@craft
```

The plugins start a local Node.js server, so Node.js ≥ 20 must be on `PATH`. If an app is not in its standard folder, set its variable (e.g. `DESIGNCRAFT_DIR`) as a system environment variable.

## DeepSeek Harness

Every plugin folder is also a DeepSeek Harness bundle. In *Plugins → Add plugin* enter the address of one plugin, click **Install** and **Enable now**:

```text
github:jhonsu01/craft-marketplace#path:/plugins/designcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/effectcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/lightcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/photocraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/vectorcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/pdfcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/filmcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/wordcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/soundcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/deckcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/gridcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/figcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/anicraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/texturecraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/materialcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/mailcraft-mcp-server
```

```text
github:jhonsu01/craft-marketplace#path:/plugins/parametric-cad-mcp-server
```

Harness does not update plugins by itself yet: to upgrade, uninstall and install again.

## Updates

Each new version of a connector is published here. In Codex, refresh the marketplace (or run `codex plugin marketplace upgrade craft`) and the plugin updates.

```bash
codex plugin marketplace upgrade craft
```

## Why a marketplace

Codex can also take a plugin as an uploaded zip, but an uploaded plugin is stored in your account and a newer zip with the same name is refused. A marketplace is a Git repository: Codex reads it, installs the plugins you choose and gets new versions with **Upgrade**.

## Other hosts

Claude Desktop, SunsamCode and other `.mcpb` hosts: download the `.mcpb` from the latest release of each connector and double-click it:

- **DesignCraft Bridge**: [designcraft-mcp-server.mcpb](https://github.com/jhonsu01/designcraft-mcp-server/releases/latest/download/designcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/designcraft-mcp-server)
- **EffectCraft Bridge**: [effectcraft-mcp-server.mcpb](https://github.com/jhonsu01/effectcraft-mcp-server/releases/latest/download/effectcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/effectcraft-mcp-server)
- **LightCraft Bridge**: [lightcraft-mcp-server.mcpb](https://github.com/jhonsu01/lightcraft-mcp-server/releases/latest/download/lightcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/lightcraft-mcp-server)
- **PhotoCraft Bridge**: [photocraft-mcp-server.mcpb](https://github.com/jhonsu01/photocraft-mcp-server/releases/latest/download/photocraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/photocraft-mcp-server)
- **VectorCraft Bridge**: [vectorcraft-mcp-server.mcpb](https://github.com/jhonsu01/vectorcraft-mcp-server/releases/latest/download/vectorcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/vectorcraft-mcp-server)
- **PdfCraft Bridge**: [pdfcraft-mcp-server.mcpb](https://github.com/jhonsu01/pdfcraft-mcp-server/releases/latest/download/pdfcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/pdfcraft-mcp-server)
- **FilmCraft Bridge**: [filmcraft-mcp-server.mcpb](https://github.com/jhonsu01/filmcraft-mcp-server/releases/latest/download/filmcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/filmcraft-mcp-server)
- **WordCraft Bridge**: [wordcraft-mcp-server.mcpb](https://github.com/jhonsu01/wordcraft-mcp-server/releases/latest/download/wordcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/wordcraft-mcp-server)
- **SoundCraft Bridge**: [soundcraft-mcp-server.mcpb](https://github.com/jhonsu01/soundcraft-mcp-server/releases/latest/download/soundcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/soundcraft-mcp-server)
- **DeckCraft Bridge**: [deckcraft-mcp-server.mcpb](https://github.com/jhonsu01/deckcraft-mcp-server/releases/latest/download/deckcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/deckcraft-mcp-server)
- **GridCraft Bridge**: [gridcraft-mcp-server.mcpb](https://github.com/jhonsu01/gridcraft-mcp-server/releases/latest/download/gridcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/gridcraft-mcp-server)
- **FigCraft Bridge**: [figcraft-mcp-server.mcpb](https://github.com/jhonsu01/figcraft-mcp-server/releases/latest/download/figcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/figcraft-mcp-server)
- **AniCraft Bridge**: [anicraft-mcp-server.mcpb](https://github.com/jhonsu01/anicraft-mcp-server/releases/latest/download/anicraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/anicraft-mcp-server)
- **TextureCraft Bridge**: [texturecraft-mcp-server.mcpb](https://github.com/jhonsu01/texturecraft-mcp-server/releases/latest/download/texturecraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/texturecraft-mcp-server)
- **MaterialCraft Bridge**: [materialcraft-mcp-server.mcpb](https://github.com/jhonsu01/materialcraft-mcp-server/releases/latest/download/materialcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/materialcraft-mcp-server)
- **MailCraft Bridge**: [mailcraft-mcp-server.mcpb](https://github.com/jhonsu01/mailcraft-mcp-server/releases/latest/download/mailcraft-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/mailcraft-mcp-server)
- **Parametric CAD Bridge**: [parametric-cad-mcp-server.mcpb](https://github.com/jhonsu01/parametric-cad-mcp-server/releases/latest/download/parametric-cad-mcp-server.mcpb) · [repo](https://github.com/jhonsu01/parametric-cad-mcp-server)

## License

Apache-2.0. The Craft apps belong to their authors (Storytold); these plugins are not affiliated with or endorsed by them.
