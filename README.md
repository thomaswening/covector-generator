# COVECTOR generator

A one-page tool that makes cover art and slides for COVECTOR, Thomas Wening's techno artist identity. It draws the COVECTOR logo, the bra ⟨ψ| over the letter-spaced name, with a set title on a generated background. A text mode makes slides with headings, paragraphs and LaTeX maths. Everything is drawn on a canvas in the browser and saved as a PNG.

## Status

In use since December 2026, on desktop and on Android (Firefox). The whole tool is [`index.html`](index.html):

- **Cover** mode: logo, title in an accent colour, optional subtitle.
- **Text** mode: `# ` headings, paragraphs, `$…$` inline maths and `$$…$$` display equations.
- **Backgrounds**: Void, Wave packet, Interference and Orbital, seeded from the text. Shuffle tries another pattern.
- **Formats**: square (3000 × 3000), Instagram portrait 4:5 (2400 × 3000), story 9:16 (2160 × 3840) and 16:9 (3840 × 2160).
- **Presets**: named looks, kept in the browser's local storage.

The page runs as a Claude artifact, which is how it is used day to day. This repository is the source of truth. A change goes through a pull request. After the merge, the artifact is republished from `index.html` on `main`.

To try a change locally, open `index.html` in a browser. Without network access, MathJax and the web fonts do not load, so maths and the logo's ψ fall back.

## Credit

- [MathJax 3](https://www.mathjax.org/) renders the LaTeX. It is loaded from cdn.jsdelivr.net, not copied into this repository.
- The fonts are [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) for the ψ and [Montserrat](https://fonts.google.com/specimen/Montserrat) for the text, both loaded from Google Fonts.

## Licence

No licence yet, so all rights are reserved. Decision open (Thomas, 16 December 2026).
