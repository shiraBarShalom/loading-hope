# Loading Hope

*Internet Explorer took its time. Childhood shouldn't have to.*

An unofficial creative entry for the Microsoft Ugly Sweater competition (Geektime).
It opens as Internet Explorer 6 on a Windows XP desktop and stalls at 99%. After that
comes a sunlit illustration of children in Internet Explorer sweaters. The yellow
balloon one girl holds slips from her hand, floats up and drifts back. The closing
note is typed out in a retro `cmd.exe` window.

- `index.html` holds the HTML, CSS, SVG and plain JavaScript. There are no
  dependencies, no build step and nothing hosted elsewhere.
- `assets/` holds the illustration (WebP with a JPEG fallback), the balloon cut out
  of it, a hair-and-hand overlay, and a blurred backdrop.
- State machine: `LOADING → STUCK → MESSAGE → TRANSFORMATION → COMPLETE`
- Skip intro (button or `Esc`), Replay, keyboard accessible, `prefers-reduced-motion` aware
- The button opens Sunrise Israel's official donation page:
  https://www.sunriseisrael.org.il/todonate

The illustration is AI-generated artwork, not a photograph of a real Sunrise Israel
or Microsoft event.

## Run locally

```bash
python -m http.server 8080
# open http://localhost:8080
```

## Deploy (GitHub Pages)

```bash
gh repo create loading-hope --public --source=. --push
gh api -X POST repos/{owner}/loading-hope/pages -f "source[branch]=main" -f "source[path]=/"
```

GitHub Pages serves the `main` branch root; each push to `main` republishes the site.
