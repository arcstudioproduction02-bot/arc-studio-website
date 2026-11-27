# ARC Studio website

A fast, static website (no database, no server, no tracking). Upload these files to GitHub and the site is live.

```
index.html           the whole website (HTML, CSS and a little JavaScript)
images/              every picture (logo, covers, artist posters, photos)
robots.txt           search-engine rules
.nojekyll            tells GitHub Pages to serve the files as they are
.github/workflows/   optional automatic publishing (see below)
```

## 1. Put it online with GitHub Pages (about 5 minutes)

1. Unzip the download. Sign in to GitHub, click **New repository**, give it a name (for example `arc-studio`), keep it **Public**, and create it.
2. On the new repository page click **uploading an existing file**. Select **everything inside the unzipped folder** (`index.html`, the `images` folder, `robots.txt`, `.nojekyll`, `README.md` and the `.github` folder), drag it into the page, then click **Commit changes**.
3. Open **Settings > Pages**. Under "Build and deployment" choose **one** of these:
   - **Deploy from a branch** (simplest): Branch `main`, folder `/ (root)`, then Save.
   - **GitHub Actions**: pick it as the Source. The included workflow then publishes the site on every change to `main`. This needs the `.github` folder to have been uploaded.
4. After about a minute your address appears at the top of the Pages screen, like `https://YOUR-NAME.github.io/REPOSITORY-NAME/`. Open it.

Some computers hide folders that start with a dot, so `.github` and `.nojekyll` may not be selected when you drag. If that happens, use **Deploy from a branch**, which works without them.

**Custom domain:** Settings > Pages > Custom domain. No code change is needed because every link in the site is relative. Once the address is known, add these two lines inside `<head>` in `index.html` (replace the address) so Facebook and Google show the right preview:

```
<link rel="canonical" href="https://YOUR-ADDRESS/">
<meta property="og:image" content="https://YOUR-ADDRESS/images/og-image.jpg">
```

## 2. Everyday edits (all inside `index.html`)

On GitHub open the file and click the pencil icon, edit, then **Commit changes**. The site updates by itself in about a minute. Every section starts with a comment such as `<!-- ===== SECTION: works ===== -->`, so use your browser's search (Ctrl+F) to jump to it.

| To change | Search for |
|---|---|
| Email, phone, WhatsApp | `arcstudioproduction02@gmail.com`, `8801609223775` |
| Facebook, Instagram, YouTube links | `facebook.com/arcstudioproduction`, `instagram.com/arc_studio_02`, `youtube.com/@Arc-Studio-02` |
| Messenger button | `m.me/arcstudioproduction` |
| Services (title and short text) | `const S=[` |
| Process steps | `const STEPS=` |
| "Why ARC Studio" points | `const W=[` |
| Project popup details (description, synopsis, credits, preview caption) | `const P=[` |
| Any other text | search for the sentence itself |

**Project popup (`const P=[`)**: one line per title, in the same order as the cards (Shadow Liner, Bio Lotus, Obsession with Smell). The parts, in order, are: title, status, description, synopsis, credits, preview caption, tagline. Leave a part out and it simply does not appear.

**Change a status** (for example "Coming soon" to "Current title"): edit the second part in `const P=[`, and remove the `<span class="tag">Coming soon</span>` on the card.

**Japanese version:** every English sentence has a Japanese partner in `const L=[` (one pair per line: English first, Japanese second). When you change an English sentence, change the same English text inside `L` and write the new Japanese beside it. If a pair is missing, that sentence shows in English on the Japanese page.

## 3. Replace or add pictures

Overwrite the file in `images/` with a new one **of the same name** (WebP or JPG, about 700 to 1000 px wide keeps the site fast). To use a different file name, change it in the first style rule of `index.html` (search for `--c1:`). Which file is which:

| Picture | File |
|---|---|
| Logo | `logo.webp` |
| Shadow Liner cover | `shadow-liner-cover.webp` |
| Bio Lotus cover | `bio-lotus-cover.webp` |
| Obsession with Smell sketch preview | `obsession-with-smell-preview.webp` |
| Artist posters | `artist-eshan-debnath.webp`, `artist-quazi-mrinmoy.webp`, `artist-prokhya-quazi.webp`, `artist-nishorgo-lohory.webp`, `artist-naymur-rahman-nayeem.webp` |
| Founder portrait | `founder-naymur.webp` |
| Stage event photo | `live-stage.webp` |
| Publishing-partners poster | `publishing-partners.webp` |
| Beat of Dhaka logo | `beat-of-dhaka-logo.webp` |
| Browser icon and share picture | `favicon.png`, `apple-touch-icon.png`, `og-image.jpg` |

## 4. Make the reels play on the page

Download each reel as an MP4 (under about 20 MB), put it in a new `videos/` folder, then in the `reels` section replace each `<a class="reel" ...>...</a>` with:

```
<video controls playsinline preload="none" poster="images/YOUR-COVER.webp" src="videos/reel-1.mp4"></video>
```

## 5. Information still needed from ARC Studio

- Spelling of the artist's surname: "Eshan Debnath" or "Eshan Debath".
- Title of the upcoming Banga shown at the stage event.
- The two reel video files, or a title and thumbnail for each reel.
- A cover or teaser image for Obsession with Smell (a sketch preview is used for now).
- A native Japanese speaker should proofread the Japanese text.

## 6. Not included yet

Separate pages for each title (such as `/works/shadow-liner`), an image gallery viewer, a sitemap and the Markdown-based content system from the original plan. They can be added on top of this version.

## 7. Preview on your own computer

Open a terminal in this folder and run `python3 -m http.server 8000`, then visit http://localhost:8000.
