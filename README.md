# Loading Hope

*Internet Explorer can wait. Childhood can't.*

An unofficial creative entry for the Microsoft Ugly Sweater competition (Geektime).
It opens as Internet Explorer 6 on a Windows XP desktop, stalls at 99%, and then
changes into a bright, colorful world. That world links to
[Sunrise Israel](https://www.sunriseassociation.org/sunrise-israel/), which runs
free camps and programs for children living with cancer.

- One `index.html` file: HTML, CSS, SVG, and plain JavaScript
- No dependencies, no build step, no external assets
- State machine: `LOADING → STUCK → MESSAGE → TRANSFORMATION → COMPLETE`
- Skip intro (button or `Esc`), Replay, keyboard accessible, `prefers-reduced-motion` aware
- The site collects no donations or personal data. The button opens Sunrise Israel's
  official donation page.

## Run locally

```bash
python -m http.server 8080
# open http://localhost:8080
```

You can also open `index.html` straight from disk.

## Deploy (GitHub Pages)

```bash
gh repo create loading-hope --public --source=. --push
gh api -X POST repos/{owner}/loading-hope/pages -f build_type=workflow
```

The included workflow (`.github/workflows/pages.yml`) publishes each push to `main`.
