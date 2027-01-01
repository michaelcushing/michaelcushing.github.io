# My website

Plain text files that GitHub turns into a website. Nothing to install.

## Put it online

1. On GitHub, create a **public** repository named `USERNAME.github.io`, using
   your own username. If you already have one, use that. Your old site will be
   replaced, so download a copy first (Code > Download ZIP), then delete any old
   `index.md` or `index.html`.
2. Unzip this folder on your computer and open it.
3. In the repository choose **Add file > Upload files**. Drag in everything
   *inside* the folder (not the folder itself), then press **Commit changes**.
4. Open **Settings > Pages**. Under "Build and deployment" choose
   **Deploy from a branch**, then branch **main** and folder **/ (root)**. Save.
5. After a minute or two the site is at `https://USERNAME.github.io`.

## Make it yours

| To change | Edit |
|---|---|
| Name, tagline, icons, menu, colour | `_config.yml` |
| About and CV pages | `about.md`, `cv.md` |
| Blog posts | files in `_posts` |
| Fonts and spacing | `assets/style.css` |

To edit on GitHub, open a file, click the pencil, then **Commit changes**.
The site updates itself shortly after. If it does not, the **Actions** tab shows
what went wrong.
