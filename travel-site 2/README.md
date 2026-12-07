# Wander Log: IS 201 Final Web Project

## Files
| File | What it is |
|---|---|
| `index.html` | Bootstrap home page (professional) |
| `resume.html` | Bootstrap HTML résumé (professional) |
| `scratch.html` | From-scratch page (no Bootstrap) |
| `css/scratch.css` | Hand-written stylesheet for the scratch page |
| `css/site.css` | Small custom layer for the Bootstrap pages |
| `app.html` | Passport Quest web app (HTML, CSS and JS all in one file) |
| `images/` | All site images (SVG, so they can't break) |

## Before you submit: edit these
1. **resume.html**: replace every `[bracketed]` value and "Your Name" with your real info. Delete any section you don't need.
2. **index.html**: change "Your Name", the About text, and the four stats (12 countries, etc.) to your real numbers.
3. **scratch.html**: change the bucket list to your own picks if you like.
4. **app.html**: put your own stamp on it (add destinations to `PLACES`, change colors or rules). The rubric rewards your contribution.

## Publish on GitHub Pages
1. Create a public repo named `yourusername.github.io`.
2. Upload **the contents** of this folder (not the folder itself) so `index.html` is at the root.
3. Open Settings → Pages and make sure the source is the `main` branch, `/ (root)`.
4. Wait 1–2 minutes, then open `https://yourusername.github.io/scratch.html`. That URL is what you submit.
5. Note that GitHub Pages is **case-sensitive**: keep file names exactly as they are.

## After it's live: check these
- The YouTube video plays. If it says "Video unavailable," open any YouTube video, click Share → Embed, and replace the `src` in `scratch.html`.
- The Tableau chart loads and is interactive. To swap it, open any viz on public.tableau.com, click Share, copy the link, and use the
  `https://public.tableau.com/views/WORKBOOK/SHEET?:embed=y&:showVizHome=no` format in the iframe `src`.
- Click every link on every page (the self-grading form asks about this).

## Rubric checklist
- [x] Professional Bootstrap pages, with no broken images, links, or social icons (there are no social icons on purpose)
- [x] HTML résumé with education, experience, skills, and awards
- [x] Scratch page built from a blank file, with no Bootstrap
  - [x] Unordered list inside an ordered list (bucket list)
  - [x] Images not from Bootstrap (postcards and header)
  - [x] Embedded YouTube video
  - [x] On-page anchors (table of contents and "Back to top")
  - [x] Custom background color (`#f6efe3`)
  - [x] Linked stylesheet `css/scratch.css` with font colors, font families, div positioning (flex and sticky), and 3+ divs
  - [x] Live, interactive Tableau embed
  - [x] Navigation back to the professional pages
  - [x] Link to the web app
- [x] Web app in a single file, linked from the scratch page
- [ ] Graduate extra page (not needed for undergrads)
