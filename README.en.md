<div align="center">

<img src="assets/logo.svg" width="96" height="96" alt="Hajimi-chan Theme Logo" />

# Hajimi-chan Theme for Google Antigravity

**Zero-injection, WCAG-audited dark UI theme plugin featuring the community *Hajimi-chan (Gemini-chan / 哈基米娘)* anime catgirl motif.**

[简体中文](README.md) · [English](README.en.md)

</div>

---

## Visual Preview

### New Chat / Home View (16:9 Illustration + Smooth Bottom Fade)
![Hajimi-chan Home Preview](docs/preview-home.png)

### 3-Pane Workspace / Chat View (Responsive Centered Full-Body SVG + Crisp Readability)
![Hajimi-chan 3-Pane Preview](docs/preview-3pane.png)

---

## Highlights

- **100% Native Official Theme Protocol (Zero Injection)**: Declarative `plugin.json` + `themes/*.json` + `assets/` bundle only — no script execution, no client patching, no CDP hooks. Works natively across **Windows, macOS, and Linux**.
- **Canonical Community *Hajimi-chan* Design**: Lavender-to-magenta wavy hair, curved ahoge, twin side hair-buns, fluffy cat ears & curling tri-color cat tail, **magenta-pink (left) × amber-gold (right) heterochromia**, cluster of 3 overlapping four-pointed star hairpins, mischievous fanged grin, and starry midnight-navy idol outfit — consistent across both Home and Chat views.
- **Responsive Anti-Cropping Layout (Single-Pane & 3-Pane Safe)**:
  - `wallpapers.chat`: Lightweight cosmic lavender-magenta-gold aurora SVG (`prefers-reduced-motion` aware);
  - `wallpapers.chatColumn`: Zero-halo transparent RGBA full-body illustration embedded inside `<svg preserveAspectRatio="xMidYMid meet">`, staying centered and uncropped from ahoge to boots across narrow 3-pane splits and wide single-pane windows.
- **WCAG AA/AAA Contrast Audited**:
  - Harmonized 3-pane elevation: Sidebar `#110E20` → Canvas `#151226` → Card/Composer `#221D3B` with `#E08CFF` primary and heterochromia magenta/gold syntax accents;
  - Prose contrast: **`16.63:1`** on base background, **`6.81:1` minimum** even over the brightest wallpaper pixels;
  - Primary button contrast: **`8.51:1`**; minimum across all 18 Prism syntax tokens: **`6.16:1`**.
- **Two Ready-to-Use Dark Presets**:
  - **`Hajimi-chan`** — Full experience (16:9 Home art + Chat aurora + centered full-body ChatColumn SVG).
  - **`Hajimi-chan Minimal`** — Identical 3-pane amethyst-magenta-gold palette and syntax highlighting without wallpapers, ideal for screen-sharing or distraction-free work.

---

## Installation

### Option 1: Antigravity CLI (Recommended)

```bash
agy plugin install https://github.com/todm0830/antigravity-hajimi-theme
```

### Option 2: Git Clone (Desktop App)

**Windows (PowerShell):**

```powershell
git clone https://github.com/todm0830/antigravity-hajimi-theme.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-hajimi-theme"
```

**macOS / Linux:**

```bash
git clone https://github.com/todm0830/antigravity-hajimi-theme.git ~/.gemini/config/plugins/antigravity-hajimi-theme
```

### Option 3: Manual ZIP Download

1. Click **Code → Download ZIP** (or grab a release archive);
2. Extract the folder containing `plugin.json` into your global Antigravity plugins directory:
   - Windows: `%USERPROFILE%\.gemini\config\plugins\antigravity-hajimi-theme\`
   - macOS / Linux: `~/.gemini/config/plugins/antigravity-hajimi-theme/`

---

## Activation

1. Open Google Antigravity (restart or refresh the desktop app if the UI hasn't indexed the newly added directory yet).
2. Open **Plugins → Installed → Hajimi-chan Theme** and click **Apply** on **`Hajimi-chan`** (or **`Hajimi-chan Minimal`**) under **Themes**.
3. You can switch presets or revert to `Default` anytime in **Settings → Appearance → Preset**.

---

## License & Unofficial Fan-Made Disclaimer

- **Theme JSON, Manifest, SVG Layout Containers & Docs**: [MIT License](LICENSE).
- **Character Wallpaper Artwork**: [CC BY-NC-SA 4.0](ASSETS-LICENSE.md) (Attribution-NonCommercial-ShareAlike). All bundled illustrations are AI-assisted original dark-UI assets shared strictly for non-commercial fan appreciation.
- **Disclaimer**: This is an independent, unofficial community fan-made theme inspired by the internet *Gemini-chan / Hajimi-chan (哈基米娘)* anime meme culture. It is not affiliated with, endorsed by, or sponsored by Google LLC, Google DeepMind, or Google Antigravity.
