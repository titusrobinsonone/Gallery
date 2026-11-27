# Gallery

A static photo and video gallery for GitHub Pages. Two pages, no build step, no outside services.

- `index.html` is the gallery visitors see.
- `admin.html` is your upload page.

## Set up (once, about five minutes)

1. Create a new **public** repository on GitHub (for example `gallery`).
2. On the repository page choose **Add file > Upload files**, drop in `index.html` and `admin.html`, and commit.
3. Go to **Settings > Pages**, set Source to **Deploy from a branch**, pick the `main` branch and `/ (root)`, and save.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/gallery/`.

## Upload photos and videos

1. Open `https://YOUR-USERNAME.github.io/gallery/admin.html`.
2. The first time, create an access token as the page describes
   (only this repository, Contents set to Read and write) and paste it in.
   It is saved in that browser only, so you do this once per device.
3. Drop files on the page and press Upload. They show up on the site about a minute later.

The same page lets you change the gallery title and delete files.

## How quality is kept

The original file is stored byte for byte in `media/full/`. Single downloads hand
out that file. Bulk downloads pack the originals into a ZIP with no compression.
The only thing generated is a small preview in `media/thumbs/` so the grid loads fast.

## Limits that come from GitHub

- 100 MB per file.
- About 1 GB for the whole site, and roughly 100 GB of visitor traffic a month.
- The site and the repository are public: anyone with the link can view and download.
