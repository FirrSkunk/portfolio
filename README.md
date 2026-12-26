# Portfolio

A plain HTML/CSS site that can be opened directly or published with GitHub Pages.

## Edit the main portfolio

- **Page text and project sections:** `index.html`
- **Résumé text and experience:** `resume.html`
- **Colors, fonts, page width, and shared spacing:** `style.css`
- **Résumé-only layout and print styles:** `resume.css`
- **Images:** keep WebP files in this folder and update the matching `src="..."` attribute in `index.html`

The HTML sections are marked with `<!-- EDIT: ... -->` comments. Update text inside the matching heading or paragraph tags, and keep the existing tags around it.

## Add or replace a project image

1. Add the image file to this folder.
2. Find the project in `index.html`.
3. Change its `<img src="...">` value.
4. Update the `alt="..."` text so the image has a useful description.

## Preview locally

Open `index.html` or `resume.html` directly in a browser. For a local server:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.
