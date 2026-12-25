# Setup

## What goes where

```
pechettijogendra/            (repository named exactly like your username)
├── README.md
├── SETUP.md
├── assets/                  (all .svg files; the README needs them)
└── .github/workflows/snake.yml
```

## 1. Update your profile repository

You already have https://github.com/pechettijogendra/pechettijogendra with a README. These files replace it. GitHub keeps the old version in the commit history.

**With Git** (recommended, keeps the folders intact). Unzip `github-profile.zip`, then:

```bash
git clone https://github.com/pechettijogendra/pechettijogendra.git
# copy the unzipped contents (including the hidden .github folder) into it
cd pechettijogendra
git add README.md SETUP.md assets .github
git commit -m "Redesign profile README"
git push
```

**In the browser:** use *Add file → Upload files* for `README.md` and the `assets` folder. Then use *Add file → Create new file*, type `.github/workflows/snake.yml` as the name, and paste the contents.

The repository must be **public**.

## 2. Turn on the snake

1. Open the repository, then **Settings → Actions → General**.
2. Make sure Actions are allowed. If you restrict actions, allow `Platane/snk` and `crazy-max/ghaction-github-pages`.
3. Open the **Actions** tab, choose **Generate contribution snake**, then **Run workflow**.
4. When it turns green, check that an `output` branch holds two SVG files.

The snake image stays broken until this first run succeeds. It then refreshes about every 12 hours. The workflow requests only `contents: write`. You don't need to create a token.

GitHub can disable scheduled workflows in a public repository after 60 days without activity. Re-enable it in the Actions tab if that happens.

## 3. Check the animations

Open https://github.com/pechettijogendra and check, on desktop and phone, in light and dark themes:

| Element | Source |
|---|---|
| Hero, dividers, headers, cards, banner, footer | your `assets/` folder |
| Typing text | readme-typing-svg.demolab.com |
| Badges | img.shields.io |
| Stats and languages | github-stats-extended.vercel.app |
| Streak | streak-stats.demolab.com |
| Views | komarev.com |
| Snake | your `output` branch |

## 4. Fix broken images

1. Right-click the broken image and open it in a new tab to read the error.
2. **Asset missing:** check the folder is `assets` and names match exactly (capitals matter).
3. **Snake shows 404:** run the workflow and check the `output` branch.
4. **Workflow fails with 403:** under Settings → Actions → General → Workflow permissions, select *Read and write permissions*, then re-run.
5. **Stats or streak fail:** these are free shared services that can be rate-limited or paused. Wait and reload. If it persists, delete that `<img>` line or self-host the service.
6. **Old image still showing:** GitHub caches images. Wait a while, or add `&v=2` to an external URL that already contains `?`.

## Keep it accurate

Update the YOLO11 wording only after you have confirmed where it runs, for example with an ONNX Runtime profile showing its nodes on `QNNExecutionProvider` and CPU fallback disabled. Change both `README.md` and `assets/project.svg`.
