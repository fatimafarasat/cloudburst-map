# Cloudburst priority map: standalone version

Interactive map from the master thesis *Cloudburst hazard screening with machine learning and GIS prioritisation of nature-based stormwater solutions in Swedish towns* (MI4002, Dalarna University), by Fatima Farasat and Pooja Singh Thakur.

It shows, for 68 Swedish towns on a grid of 50 m cells:

- the cloudburst hazard predicted by a machine-learning model trained on the official cloudburst maps
- the official cloudburst map, where one exists
- priority classes for nature-based stormwater solutions, which can be recomputed live with your own weights
- the certainty of each candidate site
- the three main reasons (SHAP) behind the hazard of any cell you click
- real flood places in Borlänge (2021), Jönköping and Habo (2024)
- a gallery of all towns

The page is a plain static website. It needs no server, database or account and runs entirely in the visitor's browser.

---

## 1. Put the website folder together (5 minutes)

The map data already exists on your laptop: step 17 (`step17_export_webmap.py`) wrote it to `thesis_run/webmap/`.

1. Open `~/Documents/Thesis_2026/thesis_run/webmap/`. It should contain `towns.json` and a folder `t/` with three files per town (`.json`, `.jpg`, `_lines.png`).
2. Copy **`index.html`** from this package into that `webmap/` folder. If an older `index.html` is already there, replace it.
3. Copy **`.nojekyll`** from this package into the same folder. It is an empty file that tells GitHub Pages to serve every file as it is.
4. **Test it on your laptop before you upload.** Double-clicking `index.html` does **not** work, because browsers block a page from reading files from your disk. Start a small local web server instead:

   ```
   cd ~/Documents/Thesis_2026/thesis_run/webmap
   python -m http.server 8000
   ```

   Then open **http://localhost:8000** in your browser and check the following:
   - Jönköping opens with eight red flood circles.
   - **All towns** shows pictures as you scroll.
   - Clicking a cell shows its values and three reasons.

   Press `Ctrl + C` in the terminal to stop the server.

The finished folder looks like this:

```
webmap/
├── index.html
├── .nojekyll
├── README.md          (optional)
├── towns.json
└── t/
    ├── joenkoeping.json
    ├── joenkoeping.jpg
    ├── joenkoeping_lines.png
    └── … (68 towns × 3 files)
```

Total size: about 25 MB. Every hosting option below accepts this.

---

## 2. Option A: GitHub Pages (recommended)

This gives you a free, permanent link such as **`https://<your-username>.github.io/cloudburst-map/`**.

1. Create a free account at **github.com**. Use a username you are happy to show in the thesis; it becomes part of the link.
2. Click **New repository**:
   - Name: `cloudburst-map`
   - Visibility: **Public**. GitHub Pages is free only for public repositories.
   - Tick **Add a README file**, then click **Create repository**.
3. Click **Add file → Upload files** and drag in the *contents* of the `webmap/` folder (`index.html`, `.nojekyll`, `towns.json` and the `t` folder), not the folder itself. Wait until all files are listed, then click **Commit changes**.
   - The upload page takes about 100 files at a time. If it complains, upload the `t` folder in two or three batches.
   - `.nojekyll` starts with a dot, so the Mac Finder hides it. Press `Cmd + Shift + .` to show hidden files.
4. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then click **Save**.
5. After 1–3 minutes the page shows **"Your site is live at https://…"**. Open the link and check it as in step 1.4.

**To update later** (for example after re-running step 17), upload the changed files again with **Add file → Upload files**. Files with the same name are replaced.

### Make the link citable with a DOI (optional, 10 minutes)

A DOI is a permanent identifier that examiners and other researchers can cite, and it keeps working even if you later delete the GitHub account.

1. Log in to **zenodo.org** with your GitHub account. Zenodo is a free research repository run by CERN.
2. In Zenodo, go to **GitHub** in the account menu and switch the `cloudburst-map` repository **On**.
3. In GitHub, open the repository → **Releases → Create a new release**, tag `v1.0`, title "Thesis version", then **Publish release**.
4. Zenodo archives that release automatically and gives it a DOI (`10.5281/zenodo.…`). Put the DOI in the thesis reference list.

---

## 3. Option B: Netlify (fastest, no account setup on GitHub)

1. Go to **app.netlify.com/drop**.
2. Drag the whole `webmap` folder onto the page.
3. Netlify gives you a link such as `https://random-name-123.netlify.app` within a minute.
4. Sign up (free) to keep the site permanently and rename it under **Site configuration → Change site name**, for example `cloudburst-map.netlify.app`.

Without signing up, a dropped site is deleted after about an hour, so sign up if you want to keep the link.

---

## 4. Option C: university web space (Dalarna University)

### How university web space usually works

Many universities give students and staff a personal folder on a university web server. Files you copy into it, usually over SFTP or a network drive, appear at an address on the university's own domain, for example `https://university.se/~username/`. Such an address looks official, but:

- it normally **disappears when your student account is closed** after you graduate
- it often needs the **university VPN** to upload files from home
- the university's IT rules decide what may be published

### What Dalarna University offers

A search of du.se found **no personal web space service for students**. What exists:

- **Profile pages and research project pages** on du.se. These are for staff and doctoral students, and are written in the university's content management system. They are not meant for hosting your own interactive web pages.
- **DiVA**, the archive where approved theses are stored in full text. DiVA stores the thesis PDF, not a running website. A link to your map inside the thesis PDF does work.

**Recommendation:** host the map on GitHub Pages (Option A), give it a DOI with Zenodo, and put the link in the thesis and in DiVA. If you would still like a du.se address, email **support@du.se** and ask whether students or the department can host a static website for a degree project. Your supervisor can also ask whether the department can link to it from a research or project page.

---

## 5. What to write in the thesis

In section 5.6 and the reference list, for example:

> Farasat, F. and Singh Thakur, P. (2026), *Cloudburst priority map: machine-learning hazard and priority sites for nature-based stormwater solutions in 68 Swedish towns* [interactive web map]. Master's thesis project (MI4002), Dalarna University. https://<your-username>.github.io/cloudburst-map/

If you created a DOI, add it at the end: `https://doi.org/10.5281/zenodo.…`. The map itself has a **Copy citation** button at the bottom of the side panel.

---

## 6. Privacy, licences and good practice

- All map layers come from open national data under the **CC0** licence: Lantmäteriet (elevation model, Topografi 50), Naturvårdsverket (NMD land cover), SGU (soil), SCB (population on 1 km squares), and the cloudburst maps of Länsstyrelsen Uppsala and Länsstyrelsen Jönköping. Publishing them is allowed, and the page names the sources.
- The map shows **no property lines, owners or addresses**, and population only as estimates per cell.
- Do **not** upload anything else from `thesis_run`: no `settings.py` or local settings files, no Geotorget or Lantmäteriet login details, and no raw data downloads. Only the contents of `webmap/` belong on the website.
- The page loads nothing from other websites and sets no cookies, so you need no cookie banner.

---

## 7. What is different from the version in Claude

- **Typed questions** ("Ask the map") are removed, because they need an AI service. The **three quick questions** remain and are answered from the map's own data.
- A **Copy citation** box has been added.
- Everything else is the same: the layers, swipe comparison, weights, cell explanations, flood places and the gallery of all towns.
