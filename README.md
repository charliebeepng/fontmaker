# Inkform — handwriting to font

Turn a photo of your handwriting into a real, installable TrueType font, right in the browser.

**Live site:** https://charliebeepng.github.io/fontmaker/

## How it works

1. **Upload a photo** of your handwriting: each character once, on plain paper, in rows with clear gaps.
2. **Check the characters.** Inkform finds every letter, reads the rows left to right, and labels them in the order you type into the character box (presets for A–Z, a–z and 0–9 included).
3. **Box any letter yourself** with *Select a letter*: drag a box around a character on your photo, type what it is, and its ink becomes that letter. Handy when a letter is missed or misread.
4. **Tune the font** with the knobs: weight, slant, smoothness, corner sharpness, roughness, tracking and word spacing.
5. **Retouch single glyphs** with a draw/erase brush and adjust scale, baseline, rotation and side spacing.
6. **Download a `.ttf`** you can install and use in any app.
7. **Set it on posters:** six poster templates with taped, framed and street-wall mockups, exportable as PNG.

Everything runs locally in your browser. Your photo is never uploaded anywhere.

## Run locally

It is a single static file. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```
