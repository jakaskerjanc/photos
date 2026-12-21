# Photos

A minimal React photo gallery for GitHub Pages.

## Add photos

Put supported image files in [`photos`](./photos):

- `.jpg` / `.jpeg`
- `.png`
- `.webp`
- `.avif`
- `.jxl` (JPEG XL; needs libjxl's `djxl` command: `apt install libjxl-tools` or `brew install jpeg-xl`, or set the `DJXL` environment variable to its path. Browsers without JPEG XL support can't show the full-size photo)

The build automatically scans that folder and writes the gallery manifest. It generates 320px, 480px, 640px and 960px wide WebP thumbnails for normal images; the browser picks the smallest one that is sharp at the photo's displayed size and the screen's pixel density. Panoramas (aspect ratio of at least 2:1) receive thumbnails sized for 480px and 960px display heights, capped at 6144px wide. Each photo also gets a 12px preview, inlined in the manifest, that is shown blurred while its thumbnail loads. Opening a photo loads its original file from `public/photos/full`; the lightbox's thumbnail strip reuses the grid thumbnails. Thumbnails are WebP quality 76, except for photos whose files are already very small for their resolution (under 0.3 bits per pixel): those are already heavily compressed, so their thumbnails use quality 90 to avoid losing what detail is left.

Published full-size photos have their metadata removed (camera details, GPS position, captions), keeping only the color profile and rotation needed to display them correctly.

The manifest is written to `src/generated/photos.ts`. It is not committed, because it is rebuilt from the photos on every `pnpm dev` and `pnpm build`, and the tiny previews inside it can differ slightly between machines. Run `pnpm dev` (or `pnpm generate:photos`) once after cloning so your editor can find it.

Generated files are reused until their source photo's modification time changes. After changing thumbnail settings in `scripts/photos.ts`, delete `public/photos/derivatives` to rebuild all thumbnails.

Photos are sorted by filename, so names such as `001.jpg`, `002.jpg`, and `003.jpg` can be used to control the order.

## Albums

Each subfolder of `photos` is an album, and the folder name is the album's title:

```
photos/
  01 Iceland 2025/
    DSC01120.avif
  02 Julian Alps/
    DSC01912-Pano.avif
```

- Albums are sorted by folder name. A leading number of up to three digits followed by a space, `-` or `_` controls the order and is hidden from the title, so `01 Iceland 2025` is shown as **Iceland 2025**. Longer numbers such as years are kept: `2024 Norway` stays **2024 Norway**.
- Each album is linked from the index in the page header and has its own URL anchor, e.g. `#iceland-2025`. The header stays at the top while scrolling and marks the album you're in.
- Photos placed directly in `photos` (not in a subfolder) are shown first, under the heading **Selected** (no heading if there are no albums).
- File names only need to be unique within an album. Two photos whose names differ only by extension or letter case (e.g. `sunset.jpg` and `Sunset.png`) stop the build with an error, because their thumbnails would share a name.
- Albums can't be nested; subfolders inside an album are ignored with a warning.
- Each album shows the dates its photos were taken (read from their EXIF, e.g. *5–17 Aug 2026*), and the lightbox shows each photo's date and camera settings. It also shows the photo's resolution and file size. Location data is never read or published.
- When there are at least two albums, a cover card for each sits at the top of the page. The cover is the album's first photo unless `album.md` names another.
- Photos with an aspect ratio of at least 2:1 get a row of their own so panoramas aren't shrunk between other photos.

### Album covers and descriptions

Add an optional `album.md` to an album folder to choose its cover and add a short description, shown under the album's title:

```
photos/
  02 Iceland/
    album.md
    DSC01120.avif
    DSC02167.avif
```

```md
---
cover: DSC02167.avif
---
Two weeks driving the Ring Road in August.
```

Both parts are optional. The description is plain text; leave a blank line between paragraphs. A cover that isn't a photo in the folder is ignored with a warning. An `album.md` directly in `photos` adds a description to the photos without an album.
- Two folders whose titles produce the same URL name (e.g. `Škocjan` and `Skocjan`) stop the build with an error. Rename one of them.

## Site name, intro and link previews

The name in the page header, the line under it and the author in the footer are set in [`src/site.ts`](./src/site.ts). Leave `intro` empty to hide the line, and `author` empty to leave the copyright line out of the footer. The name is also the page title.

The same file sets what search results and link previews (in chat apps and social networks) show:

- `description`: the text under the title. When it's empty, the intro is used, or else a list of the albums (e.g. *Photos from Iceland and Triglav.*), which stays up to date as albums are added.
- `url`: the site's public address, e.g. `https://photos.jakas.si/` or `https://<user>.github.io/photos/`. Link previews need it for their image and address, so with `url` empty they show only the name and description.
- `previewPhoto`: the photo shown in link previews, as its path inside `photos`, e.g. `Iceland/DSC01120.avif`. When it's empty, the first album's cover is used (or the first photo outside albums, if there are no albums). The build crops it to a 1200×630 JPEG without metadata, `public/photos/derivatives/link-preview.jpg`.

Chat apps and social networks cache previews, so after changing these, paste the link into the [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) and choose *Scrape Again* to refresh it there.

The browser tab icon is [`public/favicon.svg`](./public/favicon.svg), and [`public/apple-touch-icon.png`](./public/apple-touch-icon.png) (180×180) is the icon iPhones and iPads use when the site is added to the home screen.

## Run locally

```bash
pnpm install
pnpm dev
```

## Build and preview

```bash
pnpm build
pnpm preview
```

## Deploy

Push the repository's `main` branch to GitHub. The workflow in `.github/workflows/deploy.yml` builds and publishes the `dist` folder to GitHub Pages.

In the repository settings, set Pages → Build and deployment → Source to **GitHub Actions**.
