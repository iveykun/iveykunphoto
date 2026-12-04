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

## ✍️ Before you publish — remaining placeholders
Contact handle is set to **@iveykunphoto**. A couple of items still read as placeholders (shown in blue italic on the site) — edit them in `rates.html`:
- **Where you shoot** — the location FAQ
- **Turnaround time** — the delivery FAQ
- **Location** — "Montréal, QC" in `index.html` hero/footer, if different

## 🚀 Deploy to GitHub Pages (free)

### Option A — no command line
1. Create a new repo on GitHub (e.g. `photography` or `kevinyu.github.io`).
2. Upload **all files in this folder** (keep the folder structure).
3. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`. Save.
4. Wait ~1 minute. Your site is live at `https://<username>.github.io/<repo>/`
   (or `https://<username>.github.io/` if you named the repo `<username>.github.io`).

### Option B — command line (with the GitHub CLI)
From inside this folder:
```bash
git init
git add .
git commit -m "Photography portfolio site"
gh repo create kevinyu-photography --public --source=. --push
```
Then enable Pages:
```bash
gh api -X POST repos/:owner/kevinyu-photography/pages -f "source[branch]=main" -f "source[path]=/"
```
(or just turn it on in Settings → Pages as in Option A).

## Updating photos later
Drop new images into `images/gallery/` as `name.jpg` (full) + `name_t.jpg` (thumbnail),
then add a matching `<figure>` block in `index.html`. Commit and push — Pages redeploys automatically.

---
All photographs © Kevin Yu.
