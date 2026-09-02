# Cheyenne Taherkhan — Portfolio Site

A clean, custom-built (no page-builder, no watermark) portfolio site. Plain HTML/CSS/JS — no frameworks, nothing to install to edit it.

Every file sits in **one single folder, no subfolders** — this is on purpose, so uploading it anywhere (GitHub, Netlify, etc.) can't lose or scramble a folder structure.

## 1. Adding your own photos

Every photo on the site is a placeholder right now (navy blueprint-style boxes with a label). To swap one in, just replace the file **using the exact same filename** — the site will pick it up automatically, no code editing needed.

| Filename | Where it's used |
|---|---|
| `hero-portrait.jpg` | Homepage hero photo of you |
| `achievements.jpg` | Homepage "Achievements" card |
| `strengths.jpg` | Homepage "Strengths" card |
| `goals.jpg` | Homepage "Goals" card |
| `spindrift-1.jpg` – `spindrift-4.jpg` | Spindrift Tiny Homes project (4 photos) |
| `bamboo-bridge-1.jpg` – `bamboo-bridge-6.jpg` | Bamboo Bridge Design project (6 real photos already in place) |
| `architecture-1.jpg` – `architecture-6.jpg` | Architecture & Design project (6 photos) |
| `eng105-1.jpg` – `eng105-6.jpg` | Engineering 105 Drafting project (6 photos) |
| `rocketry-1.jpg`, `rocketry-2.jpg` | Rocketry Club project (add photos if you have any) |
| `cubesat-1.jpg`, `cubesat-2.jpg` | CubeSat Assembly project — placeholders for now, swap in real photos/renders as the project develops |
| `autocad-home-1.jpg`, `autocad-home-2.jpg` | AutoCAD Home Design project (add photos if you have any) |

Tips:
- Keep photos reasonably sized (under ~2MB each) so the site stays fast — any basic photo editor or an online compressor works.
- Landscape/wide photos work best for everything except `hero-portrait.jpg`, which is portrait-oriented.
- `resume.pdf` is your finished resume — replace it the same way any time you update your resume.

## 2. Editing text

Each page is a plain `.html` file you can open in any text editor (even Notepad/TextEdit, though a free code editor like VS Code is much easier to read). Text is inline in the page — search for the sentence you want to change and edit it directly.

## 3. Hosting it for free with your own domain (GitHub Pages)

1. Create a free GitHub account at github.com if you don't have one.
2. Create a new repository (public), e.g. named `portfolio`.
3. On the repo page, click "uploading an existing file," then select **every file in this folder** (all of them at once — .html files, .css, .js, .jpg images, resume.pdf) and drop them in. Since there are no subfolders, there's nothing that can get lost or rearranged.
4. Click "Commit changes."
5. Go to **Settings → Pages**, set "Source" to the `main` branch and `/ (root)`, then save.
6. GitHub will give you a live link like `https://yourusername.github.io/portfolio/` within a minute or two.
7. **Custom domain (optional):** buy a domain (Namecheap, etc. — usually $10–15/year), then in the same **Settings → Pages** section enter it under "Custom domain." GitHub will show you the DNS records to add at your domain registrar. No watermark, no builder badge, fully yours.

That's it — no monthly fee, no "Made with ___" badge anywhere on the site.

## If you already uploaded the old version and it looked broken/unstyled

That happened because GitHub's uploader lost the folder structure the first version used. This version has no folders at all, so replace everything: in your repo, select and delete all the old files, then upload every file from this folder in one go.
