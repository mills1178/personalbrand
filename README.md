# chrismills.net

Static personal homepage for Chris Mills, hosted on GitHub Pages behind Cloudflare.

## Structure

- `index.html` — self-contained homepage (HTML + CSS + inline LinkedIn SVG)
- `404.html` — fallback page
- `assets/chris-mills.jpg` — portrait photo (EXIF-stripped)
- `assets/favicon.svg` — monogram favicon
- `CNAME` — GitHub Pages custom domain (`chrismills.net`)
- `.nojekyll` — serves files directly without Jekyll
- `robots.txt` — crawler rules

## Local Preview

```bash
python3 -m http.server 8000
```
