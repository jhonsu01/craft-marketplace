<p align="center"><img src="icon.png" width="120" alt="Parametric CAD Bridge icon"></p>

<h1 align="center">Parametric CAD MCP Server</h1>

<p align="center">
  <b>English</b> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  Let Claude model 3D parts with the <b>SolidCraft</b> installed on your computer — <b>Windows, macOS and Linux</b>:<br>
  parametric parts from parameters and features, edits by parameter, STEP, STL, 3MF, OBJ and GLB, with the volume, mass and bounding box to check the work.
</p>

---

## Why

[SolidCraft](https://github.com/tangency-labs/solidcraft) is an open-source parametric 3D CAD program by Tangency Labs with a headless CLI (`solidcraft-cli`), a modelling guide for agents and an MCP mode. This [Model Context Protocol](https://modelcontextprotocol.io) server turns it into **file-in / file-out tools** for Claude, so you can ask things like:

> *"Model a 100 × 60 × 5 mm mounting plate with four M4 holes 8 mm from the corners and export STEP and STL."*
> *"Make this enclosure 20 mm longer and export it again."*
> *"Convert this STL to a STEP solid."*
> *"What is the volume and the mass of this part in PETG?"*

Sibling of [designcraft-mcp-server](https://github.com/jhonsu01/designcraft-mcp-server), [effectcraft-mcp-server](https://github.com/jhonsu01/effectcraft-mcp-server), [lightcraft-mcp-server](https://github.com/jhonsu01/lightcraft-mcp-server), [photocraft-mcp-server](https://github.com/jhonsu01/photocraft-mcp-server), [vectorcraft-mcp-server](https://github.com/jhonsu01/vectorcraft-mcp-server), [filmcraft-mcp-server](https://github.com/jhonsu01/filmcraft-mcp-server), [pdfcraft-mcp-server](https://github.com/jhonsu01/pdfcraft-mcp-server), [wordcraft-mcp-server](https://github.com/jhonsu01/wordcraft-mcp-server), [soundcraft-mcp-server](https://github.com/jhonsu01/soundcraft-mcp-server), [deckcraft-mcp-server](https://github.com/jhonsu01/deckcraft-mcp-server), [gridcraft-mcp-server](https://github.com/jhonsu01/gridcraft-mcp-server), [figcraft-mcp-server](https://github.com/jhonsu01/figcraft-mcp-server), [anicraft-mcp-server](https://github.com/jhonsu01/anicraft-mcp-server), [texturecraft-mcp-server](https://github.com/jhonsu01/texturecraft-mcp-server), [materialcraft-mcp-server](https://github.com/jhonsu01/materialcraft-mcp-server), [mailcraft-mcp-server](https://github.com/jhonsu01/mailcraft-mcp-server) and [audacity-mcp-server](https://github.com/jhonsu01/audacity-mcp-server).

## Platforms

| OS | SolidCraft package to install | Where the server finds it (no setup needed) | Status |
| --- | --- | --- | --- |
| **Windows** 10/11 (x64, x86, arm64) | MSI or portable zip | `C:\Program Files\SolidCraft`, `C:\Program Files\ArtCraft\SolidCraft`, `%LOCALAPPDATA%\Programs\SolidCraft`, `PATH` | ✅ Verified (Windows 11) |
| **Linux** (x86_64, aarch64, riscv64) | `.deb`, `.rpm` or `.tar.gz` | `/usr/bin`, `/usr/local/bin`, `/opt/solidcraft/bin`, `~/.local/bin`, `PATH` | ✅ Verified (Debian 12, headless) |
| **macOS** 11+ (Apple silicon and Intel) | `.dmg` (the app) **plus** `solidcraft-cli-<version>-macos-universal.zip` | `/Applications/SolidCraft.app`, `/usr/local/bin`, `/opt/homebrew/bin`, `~/.local/bin`, `~/bin`, `PATH` | 🟡 Supported, not yet tested on a Mac |

All downloads: [SolidCraft releases](https://github.com/storytold/solidcraft/releases) (there is also a FreeBSD tar.gz; set `SOLIDCRAFT_DIR` to it). Anywhere else: set `SOLIDCRAFT_DIR` (folder, `.tar.gz` root or `SolidCraft.app`) or `SOLIDCRAFT_CLI`.

- **macOS:** the DMG contains only the app. Unzip the separate `solidcraft-cli` zip and move `solidcraft-cli` to `/usr/local/bin` (or point `SOLIDCRAFT_CLI` at it). The first run checks Apple's notarization online.
- **Linux:** the AppImage and Flatpak contain only the app, not `solidcraft-cli`; use the deb, rpm or tar.gz. For an AppImage app, set `SOLIDCRAFT_APP` so `open_in_solidcraft` can start it. On a server without a GPU, the verified setup used `libxkbcommon0 libvulkan1 libegl1 mesa-vulkan-drivers libasound2 fontconfig`.

## How it works

| Part | What it is |
| --- | --- |
| **SolidCraft engine** (`solidcraft-cli mcp --headless`) | SolidCraft's own geometry kernel: parameters, the feature timeline (primitives, holes, fillets, shells, sketches, patterns), measurements, the STEP / STL / 3MF / OBJ / GLB writers and the view renderer. Started fresh for each job, confined to a private temporary folder, and never touches the SolidCraft app. |
| **MCP server** (Node.js) | 9 high-level tools. Runs the features as one all-or-nothing batch (a failing step saves nothing and is named), measures every body so the result can be compared with the expected numbers, and returns pictures from standard views. |

## Tools

| Tool | What it does |
| --- | --- |
| `create_part` | A parametric part: named parameters (mm, deg, expressions) and features (boxes, cylinders, holes, fillets, chamfers, shells, sketches with extrudes and revolves, patterns, mirrors) as one batch; saved as .sc, STEP, STL, 3MF, OBJ or GLB with volume, mass, bounding box and pictures |
| `edit_part` | A .sc design or STEP part with parameters changed (the model rebuilds) or features added; volume before and after; saved as a copy |
| `export_part` | One design, a list or a folder → STEP, STL, 3MF, OBJ, GLB or .sc; STL meshes → STEP solids |
| `render_part` | Pictures from standard views (iso, front, back, top, bottom, left, right) |
| `get_part_info` | Parameters, the feature timeline, bodies, volume, area, mass and bounding box |
| `list_solidcraft_catalog` | SolidCraft's modelling guide for agents, engine commands, views and formats |
| `run_solidcraft_commands` | Any engine command plus `batch`, `measure`, `inspect_design`, `body_topology`... in one session (`$steps[N].field` references), then save |
| `open_in_solidcraft` | Open designs in the SolidCraft app |
| `get_solidcraft_status` | Platform, installation and version |

| | |
| --- | --- |
| **Reads** | .sc designs, SolidCraft scripts (.json), STEP; STL (to STEP) |
| **Writes** | .sc, STEP, STL, 3MF, OBJ, GLB, PNG views |

Units are millimetres and degrees, Z is up. Edges and faces are picked by a world point `[x, y, z]` on them. Read `list_solidcraft_catalog kind=guide` before modelling anything beyond one primitive.

## Example

```json
{
  "name": "Mounting plate",
  "parameters": { "L": 120, "W": 80, "t": 8, "d": 6 },
  "features": [
    { "id": "solid.box", "params": { "name": "Plate", "length": "L", "width": "W", "height": "t" } },
    { "id": "solid.fillet", "params": { "name": "Corners", "radius": 6, "edges": [[0,0,4], [120,0,4], [120,80,4], [0,80,4]] } },
    { "id": "solid.hole", "params": { "name": "H1", "position": [12, 12, 8], "diameter": "d", "depth": "t" } },
    { "id": "solid.hole", "params": { "name": "H2", "position": [108, 12, 8], "diameter": "d", "depth": "t" } }
  ],
  "formats": ["sc", "step", "stl"],
  "views": ["iso", "top"],
  "output_dir": "C:\\CAD"
}
```

## Requirements

- **SolidCraft** with `solidcraft-cli` (tested with **0.55.0**); see [Platforms](#platforms)
- Node.js ≥ 20 (bundled with Claude Desktop for `.mcpb` installs)

## Installation

### Claude Desktop (recommended, all platforms)

1. Download `parametric-cad-mcp-server.mcpb` from the [latest release](https://github.com/jhonsu01/parametric-cad-mcp-server/releases/latest).
2. Double-click it (or drag it into Claude Desktop → *Settings → Extensions*) and click **Install**.
3. Optional: if SolidCraft is not in a standard location, fill in its folder or the `solidcraft-cli` path in the extension settings.

### Claude Code and Cowork (plugin)

Add the marketplace `jhonsu01/sunsam-plugins` (in Claude Code: `/plugin marketplace add jhonsu01/sunsam-plugins`; in the Claude app: *Plugins → Add → Add marketplace*) and install **parametric-cad-bridge**.

### Sunsam Code

Install **Parametric CAD Bridge** from the [Sunsam Code marketplace](https://github.com/jhonsu01/marketplace-SunsamCode), or drop the `.mcpb` into *MCP → Install extension*.

### Codex (OpenAI)

**Recommended — the marketplace (gets updates):** *Plugins → Add → Add marketplace*, source `jhonsu01/craft-marketplace`, reference `main`, then install **Parametric CAD Bridge** from **Craft Bridges** ([craft-marketplace](https://github.com/jhonsu01/craft-marketplace)). New versions arrive by refreshing the marketplace. Or upload the zip (Codex then keeps it in your account and refuses a newer zip with the same name):

1. Download `parametric-cad-mcp-server-<version>-codex.zip` from the [latest release](https://github.com/jhonsu01/parametric-cad-mcp-server/releases/latest).
2. In Codex: *Plugins → Add → New plugin*, choose the zip and click **Add plugin**.
3. Codex starts the server with `node`, so Node.js ≥ 20 must be on `PATH`. If SolidCraft is not in a standard location, set `SOLIDCRAFT_DIR` or `SOLIDCRAFT_CLI` as system environment variables (Codex has no settings form for local plugins).

### DeepSeek Harness

1. *Plugins → Add plugin*, enter `github:jhonsu01/craft-marketplace#path:/plugins/parametric-cad-mcp-server` and click **Install**, then **Enable now**.
2. Harness runs the server with its own MCP client and `node` (Node.js ≥ 20 on `PATH`); the tools appear as `mcp__parametric-cad__<tool>` and the output files as cards that open in Harness.
3. Harness does not update plugins by itself yet: to upgrade, uninstall the plugin and install it again with the same address.

### Claude Code / other MCP clients

```bash
git clone https://github.com/jhonsu01/parametric-cad-mcp-server.git
cd parametric-cad-mcp-server
npm install
npm run build
```

Windows:

```bash
claude mcp add solidcraft -- node "%CD%\dist\bundle.cjs"
```

macOS / Linux:

```bash
claude mcp add solidcraft -- node "$PWD/dist/bundle.cjs"
```

## Configuration

| Variable | Meaning |
| --- | --- |
| `SOLIDCRAFT_DIR` | SolidCraft folder, one of its executables, a `.tar.gz` root (with `bin/`) or `SolidCraft.app`. Default: auto-detect |
| `SOLIDCRAFT_CLI` | Path of `solidcraft-cli` / `solidcraft-cli.exe` (wins over `SOLIDCRAFT_DIR`) |
| `SOLIDCRAFT_APP` | Path of the desktop app when it lives elsewhere (e.g. a Linux AppImage) |
| `SOLIDCRAFT_MCP_TIMEOUT` | Maximum seconds per engine call (default 3600) |

## Safety

- Files are **never overwritten** unless `overwrite: true`: a free name (`_2`) is used in folders and an existing `output_path` is an error. Inputs are only read; an edited file is saved only as a new copy (`_edited`).
- All paths must be absolute. The engine runs headless, confined to a private temporary folder for each job (the inputs are copied in, the outputs moved out), and never touches the SolidCraft app.
- Everything runs locally with no network access. Each job uses a private engine in a temporary folder that is deleted at the end.

## Development

```bash
npm run build       # TypeScript + single-file bundle (dist/bundle.cjs)
npm test            # unit tests (Windows, macOS and Linux path logic)
npm run test:e2e    # 22 end-to-end checks over real MCP stdio (a synthetic plate)
npm run pack:mcpb   # parametric-cad-mcp-server.mcpb
npm run pack:codex  # Codex / DeepSeek Harness plugin zip
```

Linux test in Docker (unpack `solidcraft-<version>-linux-x86_64.tar.gz` first):

```bash
docker run --rm -v "$PWD:/work:ro" -v "/path/to/solidcraft-0.55.0-linux-x86_64:/opt/solidcraft:ro" -e SOLIDCRAFT_DIR=/opt/solidcraft -w /work node:22-bookworm bash -c "apt-get update && apt-get install -y libxkbcommon0 libvulkan1 libegl1 mesa-vulkan-drivers libasound2 fontconfig && node scripts/e2e.mjs"
```

## License

Apache-2.0. SolidCraft is © its authors (Tangency Labs), MIT or Apache-2.0.
This project is not affiliated with or endorsed by SolidCraft or Tangency Labs.
The SolidCraft name belongs to its maintainers and is used here only to say which app this connector works with; this project does not use the SolidCraft logo or icon.
