# iama77.github.io

Personal site for Amirhossein Armanfar: a resume, a full CV, and project write-ups covering NVIDIA H200 infrastructure,
offline AI, detection engineering, digital forensics and applied machine learning.

Live at <https://iama77.github.io>

## Pages

| File | What it is |
|---|---|
| `index.html` | Resume and selected work. Print it to get a PDF. |
| `cv.html` | Full curriculum vitae, long form. |
| `projects.html` | Project write-ups with measured results and stated limits. |
| `style.css` | Shared stylesheet. Light and dark, and a print stylesheet. |

## Notes

Plain HTML and CSS. No build step, no framework, no JavaScript.

No analytics, no trackers, no external requests of any kind. Nothing is fetched from a
CDN, no fonts are loaded from a third party, and no cookies are set. Everything the
browser needs is in the four files above.

The text is plain ASCII throughout. No zero-width characters, no bidirectional marks,
no non-breaking or unusual spaces, no byte-order marks, and no hidden metadata.

## Local preview

```bash
python -m http.server 8080
```

Then open <http://127.0.0.1:8080>.
