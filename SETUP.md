# 📘 SETUP — Animated GitHub Profile for `nikhilhonkalaskar-coder`

This guide deploys your animated dark-neon profile README to GitHub and shows
how to swap in **your own GIF**. Total time: ~5 minutes.

---

## 1. What you got

Inside `download/`:

```
download/
├── README.md            ← your animated profile (copy this to GitHub)
├── SETUP.md             ← this guide
└── assets/
    └── coding.gif       ← custom dark-neon terminal-typing animation (560×332, ~415 KB)
```

The README is fully animated and pulls your **real** GitHub data (repos,
languages, streak, views) automatically. Nothing is hard-coded except your
bio/projects text, which I tailored to your actual profile.

---

## 2. Deploy it to your GitHub profile

GitHub shows a profile README only when a repo exists with the **exact same
name as your username**.

1. Go to **https://github.com/new**
2. Repository name → type exactly: `nikhilhonkalaskar-coder`
   (must match your username; GitHub will show a green hint:
   *"You found a secret! nikhilhonkalaskar-coder/nikhilhonkalaskar-coder is a ✨special✨ repository"*)
3. Set it **Public**, check **"Add a README file"**, click **Create repository**.
4. In that new repo, click **Add file → Upload files** and drag:
   - `README.md` (replace the auto-created one — confirm overwrite)
   - the entire `assets/` folder (with `coding.gif` inside)
   - Tip: to upload the folder, click **Add file → Create new file**, type
     `assets/coding.gif` in the name box, then drag the GIF into the editor.
     Or clone the repo locally (see option B below).
5. Commit. Open **https://github.com/nikhilhonkalaskar-coder** — your animated
   profile is live. 🎉

### Option B — upload via command line (recommended for the assets folder)

```bash
git clone https://github.com/nikhilhonkalaskar-coder/nikhilhonkalaskar-coder.git
cd nikhilhonkalaskar-coder
# copy the files from this download folder into the cloned repo:
cp /path/to/download/README.md .
mkdir -p assets
cp /path/to/download/assets/coding.gif assets/
git add README.md assets/coding.gif
git commit -m "feat: animated dark-neon profile"
git push
```

---

## 3. Swap in YOUR own GIF ⭐

You said you wanted to add a specific GIF, but the link got cut off. Here's how
to add it once you have it. Pick **one** method:

### Method A — same file name (easiest)
Replace `assets/coding.gif` with your file, **keep the name `coding.gif`**.
Re-upload/commit. Done — no code changes needed.

> If your GIF has a different extension (`.png`, `.webp`, `.mp4`), use Method B.
> Note: GitHub READMEs do **not** autoplay `.mp4`; use `.gif` or `.webp` for
> motion.

### Method B — edit the image URL
Open `README.md`, find this line near the top:

```html
<img src="assets/coding.gif" width="560" alt="Nikhil Honkalaskar — animated coding terminal" />
```

Replace `assets/coding.gif` with **any** of:
- a file in your repo: `assets/my-gif.gif` (upload it first)
- a raw GitHub URL: `https://raw.githubusercontent.com/nikhilhonkalaskar-coder/nikhilhonkalaskar-coder/main/assets/my-gif.gif`
- any public direct link: `https://example.com/your-gif.gif`

Adjust `width="560"` to taste (keep ≤ 600 so it fits on mobile).

Commit and you're done.

---

## 4. Make the stat cards 100% reliable (optional but recommended)

The stat/project cards use the shared public instance at
`github-readme-stats.vercel.app`. Because thousands of profiles share it, it
sometimes returns a blank card due to GitHub API rate limits. To make your
stats always render, deploy your **own** free copy (takes ~2 min):

1. Go to **https://github.com/anuraghazra/github-readme-stats**
2. Click **Deploy to Vercel** (button in that repo's README).
3. Sign in with GitHub, create the project. When asked for a
   `GITHUB_TOKEN` env var, create a personal access token at
   **Settings → Developer settings → Personal access tokens (classic)**
   with scope `public_repo` and paste it.
4. After deploy you get a URL like `your-stats.vercel.app`.
5. In your `README.md`, **find & replace** every occurrence of
   `https://github-readme-stats.vercel.app`
   with `https://your-stats.vercel.app` (use your real Vercel domain).
6. Commit. Your stats now render reliably.

> The streak card and profile-views counter are already on separate, stable
> hosts, so they don't need this.

---

## 5. (Bonus) Animated contribution snake

For an extra animated touch — a neon snake that "eats" your contribution
graph — add this GitHub Action to your profile repo:

1. In your profile repo: **Actions → new workflow**, or create
   `.github/workflows/snake.yml`.
2. Paste the standard snake action (search GitHub for
   `Platane/snake` or `github-contribution-grid-snake`) — it runs daily and
   commits `assets/github-contribution-grid-snake.svg` to your repo.
3. Add to `README.md`:
   ```html
   <img src="assets/github-contribution-grid-snake.svg" alt="Contribution snake" />
   ```
4. Recolor it neon by passing `--color-snake=00f5ff --color-darker=0d0d18`
   (action supports `--color` flags).

This is optional — your profile is already animated without it.

---

## 6. Troubleshooting

| Symptom | Fix |
| --- | --- |
| GIF not showing / broken image | The `assets/` folder wasn't uploaded. Re-upload `assets/coding.gif` to the profile repo. Path is case-sensitive — keep it lowercase. |
| Stat cards blank | Shared instance rate-limited. Do step 4 (self-host on Vercel). |
| Typing header not animating | Your browser/region may block `herokuapp.com`. Replace the `readme-typing-svg.herokuapp.com` host with `readme-typing-svg.deno.dev` in `README.md`. |
| Streak card shows 0 | Streaks update with a delay; ensure you've committed today. |
| Mobile layout | All sections are centered and width-capped; nothing exceeds ~600px. |
| Want to change neon colors | Edit the hex codes: cyan `00f5ff`, magenta `ff2bd6`, purple `9D00FF`, bg `0d0d18`, text `c8c8e6`. Search & replace in `README.md`. |

---

## 7. What's animated (recap)

- 🎞️ Hero **GIF** — custom dark-neon terminal typing your real info (swap for your own anytime)
- ⌨️ **Typing header** — animated SVG cycling through your roles
- 📊 **Stat cards** — animated SVGs that count up on load
- 🔥 **Streak card** — animated fire/ring
- 🏷️ **Tech badges** — neon skill icons
- 📌 **Project cards** — neon-themed pinned-repo cards
- 👀 **Profile views** — animated counter
- ⚡ Footer — animated typing sign-off

Enjoy your new profile! 💜
