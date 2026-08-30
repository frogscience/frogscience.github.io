# frogscience.github.io

Public portfolio for Henrique A. C. Maia, served by GitHub Pages at
<https://frogscience.github.io>.

## Structure

- `index.html` — research track: doctoral work, publications, research software.
- `consulting.html` — consulting track: services offered to private clients.
- `assets/style.css` — the whole visual layer. No build step, no framework.

Static HTML on purpose. There is no Jekyll build to fail, and the site renders
identically from a local file and from Pages.

## Editing rules

- Only publish facts that can be checked. Publications come from ORCID
  `0000-0002-1817-3765`; a manuscript is listed once its editorial status is
  settled, not while it is a draft.
- Municipal advisory work for CPA/SEUMA is confidential and never appears here,
  in any form.
- Consulting clients, survey locations and report contents are confidential.
  Describe methods in general terms only.
- Unreleased software is marked as such. `BAT.ranID` stays marked
  "not yet released" until the shared layer is separated from client data.

## Local preview

```sh
python3 -m http.server 8000 --directory .
```

Then open <http://localhost:8000>.
