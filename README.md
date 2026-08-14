# Blob — public website

The marketing, support and privacy pages for **Blob**, an iOS gut health tracker.
Served by GitHub Pages at <https://blobgutapp.github.io/>.

| Page | Live URL | Used for |
| --- | --- | --- |
| `index.html` | `/` | App Store Connect **Marketing URL** |
| `support.html` | `/support.html` | App Store Connect **Support URL** |
| `privacy.html` | `/privacy.html` | App Store Connect **Privacy Policy URL** |

Because this repo is named `blobgutapp.github.io`, Pages serves it from the domain
root — there is no `/repo-name/` path segment in the URLs.

**This repo is public and contains only the website.** The app source lives in a
separate private repo and is deliberately not here.

## Editing

These four files are a copy of the `docs/` folder in the private app repo, which is
where they were originally written. If you change a page in one place, copy it to the
other — otherwise the live site and the app repo drift apart.

No build step, no frameworks, no webfonts, no external requests. Plain HTML and one
stylesheet, so what you see in the file is exactly what ships. To preview locally:

```bash
python3 -m http.server 8000
```

## Contact address

Every page points at `blobgutapp@gmail.com`. That address is deliberate: it is the
public face of the app and is kept separate from any personal account. The same
address is sent as the contact in the app's Open Food Facts `User-Agent` header, so
if it ever changes it has to change in both places — this repo and
`OpenFoodFactsService.swift`.

## Keeping it accurate

`privacy.html` describes real app behaviour, including the current limits of the
in-app export and delete buttons. If that behaviour changes, this page has to change
in the same release — App Review treats the privacy policy as a commitment, not
marketing copy.
