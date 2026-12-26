# Starlight Theme for Google Antigravity

Live CSS-animated dark theme for **Google Antigravity Desktop App (v2.42.0+)** and **Antigravity CLI (v1.6.1+)**, built from the high-resolution Starlight / *Hail Mary* artwork and a WCAG AA dark palette.

## Features

- **Live seamless-tiled SVG wallpapers** (`assets/starlight-home.svg`, `assets/starlight-chat.svg`, `assets/starlight-column.svg`) — script-free and under the 512 KiB limit:
  - Native `2000×1301` WebP artwork embedded inside `starlight-home.svg` (~356 KiB).
  - 3 parallax layers of 2D radial-gradient volumetric light streams aligned to `-38°` (28s / 18s / 12s seamless tiled loops — zero hard edges, zero diagonal aliasing, zero pop-in).
  - Soft breathing gold & violet aurora glows plus a gentle warm sheen along the spacecraft nose cap.
  - SVG `<mask>` keeps the astronaut and *Ave Maria* spacecraft hull razor-sharp while starlight streams around them.
  - Full `@media (prefers-reduced-motion: reduce)` support and a center readability scrim in Chat view.
- **WCAG AA Dark Palette & Prism Syntax** (`themes/starlight.json`) — `#13131C` / `#1A1925` / `#211F2E` surfaces, `#F3E9DC` text, `#D6A146` gold accent, `#C3ABE2` violet links.
- **Matching CLI Color Scheme** (`cli-themes/starlight.json`) — all 23 UI color roles and 13 syntax tokens with `paintScreen: true`.

## Install in Antigravity Desktop App (v2.42.0+)

> Custom theme plugins require the **local Antigravity Desktop App (v2.42.0+)** (not yet supported in Antigravity Web).

### Option A — One-command install via `agy` CLI

```bash
agy plugin install https://github.com/senku14x/antigravity-starlight-theme
```

### Option B — Manual clone into global plugins folder

- **macOS / Linux:**
  ```bash
  mkdir -p ~/.gemini/config/plugins
  git clone https://github.com/senku14x/antigravity-starlight-theme.git ~/.gemini/config/plugins/starlight-theme
  ```
- **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\plugins" | Out-Null
  git clone https://github.com/senku14x/antigravity-starlight-theme.git "$env:USERPROFILE\.gemini\config\plugins\starlight-theme"
  ```

### Activate the theme

1. Open **Antigravity Desktop App** (`v2.42.0+`; restart once if it was already open).
2. Click **Plugins** in the left sidebar → **Installed** → **Starlight** (ensure it is toggled **On**).
3. Under **Themes**, click **Apply** on the **Starlight** card.
4. Switch or revert anytime under **Settings → Appearance → Preset** (make sure appearance is set to **Dark**).

## Install in Antigravity CLI (v1.6.1+)

Inside an interactive `agy` session, run:

```text
/theme import https://github.com/senku14x/antigravity-starlight-theme/blob/main/cli-themes/starlight.json
```

Or copy `cli-themes/starlight.json` directly into `~/.gemini/antigravity-cli/themes/starlight.json` and run `/theme starlight`.
