# 📘 SETUP — Animated GitHub Profile for `nikhilhonkalaskar-coder` (Next-Level)

This guide deploys your **next-level animated dark-neon profile** to GitHub and
shows how to swap in **your own GIF**, enable the contribution-snake, and keep
stats reliable. Total time: ~6 minutes.

---

## 1. What you got

A suite of **7 custom hand-built animated SVGs** (they animate in the browser
via SMIL when loaded as `<img>` — verified in real Chromium) plus live GitHub
widgets, arranged in a bento layout.

```
download/
├── README.md                       ← your animated profile (copy to GitHub)
├── SETUP.md                        ← this guide
├── .github/workflows/
│   └── snake.yml                   ← optional animated contribution-snake Action
└── assets/
    ├── banner.svg                  ← animated neon hero title (shine sweep + particles + scanline)
    ├── monogram.svg                ← rotating neon rings + orbiting dots + "NH"
    ├── terminal.svg                ← animated neon terminal typing your real info
    ├── status.svg                  ← radar-ping "Available for work"
    ├── divider.svg                 ← traveling neon dash
    ├── follow-cta.svg              ← pulsing "★ Follow for more builds" button
    ├── wave-footer.svg             ← scrolling neon waves
    ├── coding.gif                  ← (bonus) raster terminal GIF — a swap target if you prefer GIFs
    └── projects/                   ← 6 project preview images (dark-neon concept mockups, one per repo)
```

> The 6 project preview images in `assets/projects/` are **AI-generated concept
> mockups** styled to the dark-neon theme — they represent each project's
> purpose, not actual screenshots. Swap any for a real screenshot using the
> **same filename** (e.g. `assets/projects/ar-niture.png`) and it drops in
> automatically.

The README pulls your **real** GitHub data (repos, languages, streak, views)
automatically. Only your bio/projects text is hard-coded — tailored to your
actual profile.

> Note: the public `github-profile-trophy` and `github-readme-activity-graph`
> services now return **HTTP 402 (paid)**, so they are NOT used. The animated
> terminal + banner + snake replace them with custom, reliable visuals.

---

## 2. Deploy it to your GitHub profile

GitHub shows a profile README only when a repo exists with the **exact same
name as your username**.

1. Go to **https://github.com/new**
2. Repository name → type exactly: `nikhilhonkalaskar-coder`
   (GitHub shows: *"You found a secret! …is a ✨special✨ repository"*)
3. Set it **Public**, check **"Add a README file"**, click **Create repository**.
4. Upload **everything** from this `download/` folder into the repo root:
   - `README.md` (overwrite the auto-created one)
   - the whole `assets/` folder (8 files)
   - the `.github/workflows/snake.yml` folder (for the bonus snake)
5. Commit. Open **https://github.com/nikhilhonkalaskar-coder** — it's live. 🎉

### Option B — command line (recommended, handles folders cleanly)

```bash
git clone https://github.com/nikhilhonkalaskar-coder/nikhilhonkalaskar-coder.git
cd nikhilhonkalaskar-coder
# copy everything from this download folder into the cloned repo:
cp /path/to/download/README.md .
cp -r /path/to/download/assets .
mkdir -p .github/workflows
cp /path/to/download/.github/workflows/snake.yml .github/workflows/
git add README.md assets .github
git commit -m "feat: next-level animated dark-neon profile"
git push
```

> The SVGs are referenced via relative paths like `assets/banner.svg`.
> `raw.githubusercontent.com` now serves `.svg` as `image/svg+xml`, so they
> render **and** animate. If you ever want a global CDN instead, swap
> `assets/banner.svg` →
> `https://cdn.jsdelivr.net/gh/nikhilhonkalaskar-coder/nikhilhonkalaskar-coder@main/assets/banner.svg`
> (jsDelivr serves the correct type and caches worldwide).

---

## 3. Swap in YOUR own GIF ⭐

Your original message got cut off at *"add this gif to"*, so no GIF link came
through. The profile is already fully animated without one. When you have your
GIF, pick **one** method:

### Method A — replace the animated terminal with your GIF
Open `README.md`, find the **Live Terminal** section:
```html
<img src="assets/terminal.svg" width="640" alt="Animated neon terminal…" />
```
Change `assets/terminal.svg` to your GIF, e.g. `assets/my-gif.gif` (upload it
into `assets/` first), or any direct URL. Keep `width` ≤ 640 for mobile.

### Method B — add the GIF as a new block
Paste a new line anywhere between sections, e.g. under the hero banner:
```html
<div align="center"><img src="assets/my-gif.gif" width="480" alt="my gif" /></div>
```

### Method C — same-name swap (no code edits)
Drop your file into `assets/` as `coding.gif` (overwriting the bonus one), then
reference `assets/coding.gif` wherever you want it.

> GitHub READMEs do **not** autoplay `.mp4`. Use `.gif` or `.webp` for motion.
> Paths are case-sensitive — keep filenames lowercase.

---

## 4. Make the stat cards 100% reliable (recommended)

The stat/project cards use the shared public instance at
`github-readme-stats.vercel.app`. Because thousands of profiles share it, it
sometimes returns a blank card due to GitHub API rate limits. Deploy your own
free copy (~2 min):

1. Go to **https://github.com/anuraghazra/github-readme-stats**
2. Click **Deploy to Vercel** (button in that repo's README).
3. Sign in with GitHub. When asked for a `GITHUB_TOKEN` env var, create a
   personal access token at **Settings → Developer settings → Personal access
   tokens (classic)** with scope `public_repo` and paste it.
4. After deploy you get a URL like `your-stats.vercel.app`.
5. In `README.md`, **find & replace** every `https://github-readme-stats.vercel.app`
   with `https://your-stats.vercel.app`.
6. Commit. Stats now render reliably.

> The streak card and profile-views counter are on separate, stable hosts.

---

## 5. (Bonus) Enable the animated contribution snake

A snake that "eats" your real contribution graph — fully animated SVG. The
workflow file is already included at `.github/workflows/snake.yml` (verified
`Platane/snk/svg-only@v3` syntax; it pushes the SVG to an `output` branch).

1. After pushing the repo (step 2), go to **Actions → "Snake" → Run workflow**
   (it also runs daily automatically).
2. Wait ~1 min for the run to finish. It creates an `output` branch with
   `github-contribution-grid-snake-dark.svg`.
3. In `README.md`, find the commented line near the **Featured Projects**
   section and **remove the `<!--` … `-->`** around the `<img … snake …>`.
4. Commit. The animated snake appears.

> Want neon snake colors? The `snk` action supports color query params on the
> output path (e.g. `?palette=github-dark&color_snake=00f5ff&color_darker=0d0d18`).
> See https://github.com/Platane/snk for the full list.

---

## 6. Troubleshooting

| Symptom | Fix |
| --- | --- |
| SVGs not showing / broken | The `assets/` folder wasn't uploaded. Re-upload all 8 files. Filenames are case-sensitive — keep lowercase. |
| SVGs show but don't animate | Use a modern browser (Chrome/Firefox/Safari/Edge). SMIL runs in all of them for SVG-as-`<img>`. Very old browsers won't. |
| Stat cards blank | Shared instance rate-limited → do step 4 (self-host on Vercel). |
| Typing header not animating | Region may block `herokuapp.com`. Replace host `readme-typing-svg.herokuapp.com` with `readme-typing-svg.deno.dev` in `README.md`. |
| Snake not appearing | The Action hasn't run, or the `<img>` line is still commented out. Run the workflow, then uncomment. |
| Streak card shows 0 | Streaks update with a delay; commit something today. |
| Mobile layout | Images scale to the screen; 2-column bento rows may scroll sideways on very narrow phones (normal for profile READMEs). |
| Change neon colors | Hex codes: cyan `00f5ff`, magenta `ff2bd6`, purple `9D00FF`, bg `0d0d18`, text `c8c8e6`. For SVGs, edit the generator `scripts/make_svgs.py` and re-run, or search/replace inside each `.svg`. |

---

## 7. What's animated (recap)

Custom animated SVGs (all verified rendering + animating in Chromium):
- 🌃 **banner.svg** — neon title with sweeping shine, drifting particles, scanline, drawing underline
- 🌀 **monogram.svg** — counter-rotating dashed neon rings with orbiting dots around "NH"
- 💻 **terminal.svg** — neon terminal that types your real `whoami` / role / stack / projects + blinking cursor
- 🟢 **status.svg** — radar-ping "Available for work"
- ➖ **divider.svg** — traveling neon dash between every section
- ⭐ **follow-cta.svg** — pulsing follow button with shimmer
- 🌊 **wave-footer.svg** — three scrolling neon waves

Plus live widgets: animated typing header, stats cards, top languages, streak,
neon skill icons + badges, pinned project cards, profile-views counter — and
the optional animated contribution snake.

Enjoy your next-level profile! 💜
