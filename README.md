# Alex Rivera - Portfolio

A four-page personal portfolio built with plain HTML and CSS.
No JavaScript, no frameworks, no build step.

## Open it

Double-click `index.html`. That is it - everything works offline.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home |
| `about.html` | About |
| `projects.html` | Skills & Projects |
| `contact.html` | Contact |

## Replace the photo

1. Save your photo as `assets/img/portrait.jpg` (overwrite the existing file).
2. Best result: a vertical portrait, roughly 4:5, at least 800 x 1000 px.
3. In `index.html`, search for `REPLACE YOUR PHOTO HERE` and update the `alt`
   text and the caption underneath.

The frame, the hover zoom and the offset accent border are all handled in
`assets/css/style.css` (section 07).

## Make it yours

- **Name** - search for `Alex Rivera` across all four HTML files.
- **Email** - search for `hello@alexrivera.dev`.
- **Location** - search for `Nairobi, Kenya`.
- **Social links** - search for `github.com`, `linkedin.com`, `x.com`.
- **Colours and fonts** - edit the design tokens at the top of
  `assets/css/style.css` (the `:root { ... }` block).
- **Projects** - edit the `<article class="project">` blocks in `projects.html`.
- **Skill levels** - change `style="--level: 90%"` on each `.skill__fill`.

## Contact form

The form uses a `mailto:` action, so submitting it opens the visitor's mail app.
To collect messages properly, replace the `action` attribute in `contact.html`
with a form endpoint (Formspree, Netlify Forms, or your own backend).

## File structure

```
.
|-- index.html
|-- about.html
|-- projects.html
|-- contact.html
|-- favicon.png
`-- assets
    |-- css
    |   `-- style.css
    `-- img
        |-- portrait.jpg
        |-- gaming-codm.jpg
        |-- gaming-efootball.jpg
        |-- project-1.jpg
        |-- project-2.jpg
        `-- project-3.jpg
```

## Publishing

Upload the whole folder to any static host - GitHub Pages, Netlify, Vercel,
Cloudflare Pages - and it will work as-is.
