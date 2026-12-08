# Phrond Annotate

Phrond Annotate adds expressive text, arrows, and hand-drawn circles to photos entirely in the browser.

## Development

```bash
python3 app.py --port 8002
```

Then open `http://127.0.0.1:8002/`. The local server uses shared styles and
scripts from a sibling `fern-landing` checkout. Landing serves the integrated
editor at `/tools/annotate/`.

## Editor layout

`index.html` places the drawing canvas beside the import controls. The canvas
and its desktop and narrow-screen fit are owned by `static/annotate.css`. The
shared panel and frame surfaces are siblings of the bitmap area.
