# Kevin Yu — Photography

A static photography portfolio site (home + Rates/FAQ), built with plain HTML/CSS/JS.
No build step, no dependencies — ready to host **free** on GitHub Pages.

```
kevinyu-photography/
├── index.html          # home: name, gallery, Rates & FAQ button
├── rates.html          # rates, equipment, FAQ
├── css/style.css
├── images/
│   ├── hero.jpg
│   └── gallery/        # *.jpg (full) + *_t.jpg (thumbnails)
├── .nojekyll           # tells GitHub Pages to serve files as-is
└── README.md
```

## Updating photos later
Drop new images into `images/gallery/` as `name.jpg` (full) + `name_t.jpg` (thumbnail),
then add a matching `<figure>` block in `index.html`. Commit and push — Pages redeploys automatically.

---
All photographs © Kevin Yu.
