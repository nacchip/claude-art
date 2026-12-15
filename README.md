> [!IMPORTANT]
> **Note:** Gemini AI was used when writing the code.

# Claude Art

Web ASCII & Unicode halftone studio styled after Claude / Anthropic. It converts images into glyph grids rendered on a `<canvas>` with pan and zoom, preset styles, tone controls, and exports to PNG, SVG, plain text, or a colored HTML `<span>` snippet.

<p align="center">
  <a href="https://claude-art.surge.sh/img/heart.svg" target="_blank" rel="noopener noreferrer"><img src="https://claude-art.surge.sh/img/heart.svg" alt="Claude Art heart preview" width="350" /></a>
  <a href="https://claude-art.surge.sh/img/mascot.svg" target="_blank" rel="noopener noreferrer"><img src="https://claude-art.surge.sh/img/mascot.svg" alt="Claude Art mascot preview" width="350" /></a>
</p>

Everything runs client-side in a single `index.html` (also hosted [here](https://claude-art.surge.sh))

## How to Use

1. Open the HTML file or the web page in any modern browser.
2. Load an image by clicking **browse** / the dropzone, dragging a file anywhere onto the window, pasting with `Ctrl+V` / `Cmd+V`, or picking one of the built-in sample scenes (`01 · BUST`, `02 · ORBIT`, `03 · RIDGE`).
3. Switch presets (`Claude Code CLI`, `Terminal Sparkles`, `Dense Halftone`, `Editorial Stipple`), adjust **Glyph Resolution** and tone/typography sliders, and export via **Save** (`PNG` 3× Retina or `SVG`), **Export HTML**, or **Copy ASCII**.

## Controls & Features

`Canvas stage`: Scroll wheel zooms toward the cursor (`25%`–`600%`), left-drag pans, double-click or **Fit** resets the view, and **Shimmer** animates bright star glyphs.

`Aspect & resolution lock`: Grid rows follow the source image proportions without stretching wide Unicode glyphs (`✢ ✳ ✶ ✻ ✽`), and changing **Glyph Resolution** (`cols`) keeps the physical stage box size consistent.

`Themes`: Toggle between **CLI Dark** and **Editorial Light**.

---

> made with love by [@nacchip](https://t.me/nacchip)
