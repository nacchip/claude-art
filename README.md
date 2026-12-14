> \[!IMPORTANT\]
> **Note:** Gemini AI was used when writing the code.

# Claude Art

Local browser-based ASCII & Unicode halftone studio styled after Claude / Anthropic. It converts images into vector glyph grids with pan and zoom, preset styles, tone controls, and exports to PNG, SVG, plain text, or a colored HTML `<span>` snippet.

Everything runs client-side in a single `index.html` (or `claude_glyph_studio.html`) file with no backend.

## How to Use

1. Open the HTML file in any modern browser (or host it on GitHub Pages).

2. Load an image by clicking **browse** / the dropzone, dragging a file anywhere onto the window, pasting with `Ctrl+V` / `Cmd+V`, or picking one of the built-in sample scenes (`01 · BUST`, `02 · ORBIT`, `03 · RIDGE`).

3. Switch presets (`Claude Code CLI`, `Terminal Sparkles`, `Dense Halftone`, `Editorial Stipple`), adjust **Glyph Resolution** and tone/typography sliders, and export via **Save** (`PNG` 3× Retina or `SVG`), **Export HTML**, or **Copy ASCII**.

## Controls & Features

* **Vector stage**: Scroll wheel zooms toward the cursor (`25%`–`600%`) at full vector sharpness, left-drag pans, double-click or **Fit** resets the view, and **Shimmer** animates bright star glyphs.

* **Aspect & resolution lock**: Grid rows follow the source image proportions without stretching wide Unicode glyphs (`✢ ✳ ✶ ✻ ✽`), and changing **Glyph Resolution** (`cols`) keeps the physical stage box size consistent.

* **Themes**: Toggle between **CLI Dark** and **Editorial Light**.

> made with love by [@nacchip](https://t.me/nacchip)
