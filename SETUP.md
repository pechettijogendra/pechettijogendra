# GitHub Profile README — Setup Guide

This package contains the profile README and the workflow that generates the contribution-snake animation.

## Files

- `README.md` — your GitHub profile presentation.
- `.github/workflows/snake.yml` — automatically generates the contribution snake.
- `SETUP.md` — this guide.

## 1. Add the README to your profile repository

Your special profile repository must be public and named exactly:

`pechettijogendra`

1. Open https://github.com/pechettijogendra/pechettijogendra
2. Open `README.md` (or create it if it does not exist).
3. Replace its contents with the supplied `README.md`.
4. Commit the change to the `main` branch.

The README appears on your GitHub profile at https://github.com/pechettijogendra.

## 2. Add the contribution-snake workflow

In the profile repository, create this exact path:

`.github/workflows/snake.yml`

Paste the supplied `snake.yml` content and commit it to `main`.

The workflow:
- Runs once daily at 00:15 UTC.
- Can also be started manually from the **Actions** tab.
- Generates light and dark SVG files.
- Publishes them to a branch named `output`.

## 3. Allow GitHub Actions to write to the repository

In your profile repository:

1. Open **Settings**.
2. Select **Actions → General**.
3. Find **Workflow permissions**.
4. Choose **Read and write permissions** if repository policy allows it.
5. Save the setting.

The workflow also declares the minimum `contents: write` permission it needs. If your organization or repository policy prevents write access, the publish step will fail until permissions are adjusted.

## 4. Run and verify the workflow

1. Open the repository's **Actions** tab.
2. Select **Generate contribution snake**.
3. Click **Run workflow** and confirm.
4. Wait for the run to finish successfully.
5. Open the repository's branch selector and choose `output`.
6. Confirm that these files exist:
   - `github-contribution-grid-snake.svg`
   - `github-contribution-grid-snake-dark.svg`

The README image points to the dark SVG on the `output` branch. It may take a short time for GitHub's image cache to refresh after the first successful run.

## 5. Check external images and statistics

The README uses external image services for the typing animation, header/footer artwork, badges, statistics, streak, activity graph, and visitor counter. These services are not hosted by GitHub and may occasionally be slow, rate-limited, or unavailable.

If an image does not appear:
- Open its image URL in a browser to check whether the service responds.
- Check that the username and repository name in the URL are correct.
- Wait and refresh; image proxies may cache old responses.
- Remove or replace a service that remains unavailable.

Statistics cards may not show every private contribution or private repository metric. Their output depends on each service's configuration and availability.

## 6. Keep the profile accurate

The README describes Blender, Three.js, Figma, UI/UX, and 3D web development as learning interests. Update this wording as your experience grows.

The Snapdragon NPU Studio section deliberately distinguishes the MobileNetV2 QNN experiment from the ongoing YOLO11 NPU investigation. Update it only when new tests confirm a change.

## 7. Update your profile later

Edit `README.md` whenever your skills, projects, or interests change. Commit the changes to `main`. The contribution-snake workflow runs on its schedule or when manually dispatched.

## Troubleshooting

| Problem | What to check |
|---|---|
| Snake image is broken | Confirm the workflow succeeded and the SVG exists on the `output` branch. |
| Workflow cannot push | Check Actions workflow permissions and repository policy. |
| Typing animation is missing | Test the readme-typing-svg URL separately. |
| Statistics card is unavailable | Retry later or replace the external statistics provider. |
| Profile README does not appear | Confirm the repository is public and named exactly `pechettijogendra`. |
