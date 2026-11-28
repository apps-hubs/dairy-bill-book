# Dairy Bill Book website

The website for the Dairy Bill Book Android app: app intro, features,
screenshots, pricing, FAQ, privacy policy and data deletion page.
Plain HTML, CSS and JavaScript, no build step. Hosted free on GitHub Pages.

| Page | File |
|---|---|
| Home | `index.html` |
| Privacy policy | `privacy.html` (generated, don't edit by hand) |
| Delete your data | `delete-data.html` (generated, don't edit by hand) |

## Preview on your computer

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765

## Publish on GitHub Pages (first time)

1. On GitHub, create a **public** repository (e.g. `dairy-bill-book`).
2. In this folder:
   ```bash
   git init
   git add .
   git commit -m "Website"
   git branch -M main
   git remote add origin https://github.com/<account>/<repo>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch **main**, folder **/ (root)**, then **Save**.
4. After a minute the site is live at `https://<account>.github.io/<repo>/`.

## Update the site later

Edit files, then:

```bash
git add .
git commit -m "Describe the change"
git push
```

GitHub Pages republishes within a minute or two.

## When the privacy policy changes

`PRIVACY.md` and `DELETE_MY_DATA.md` in the app repo are the source of truth
(the app shows `PRIVACY.md` inside it). After editing them:

```bash
python3 tools/build_docs.py "../Milk Diary"
```

then commit and push. The privacy page URL never changes, so Play Console
does not need updating.

## Play Console links

- Privacy policy: `https://<account>.github.io/<repo>/privacy.html`
- Data deletion: `https://<account>.github.io/<repo>/delete-data.html`
- Website: `https://<account>.github.io/<repo>/`
