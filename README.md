# Desiree Joy Gumonod — Portfolio

Video Ad Creative / VSL Editor portfolio, hosted free on GitHub Pages.

## Put it online (about 5 minutes)

1. Sign in at github.com and click **New repository**.
2. Name it exactly `YOUR-USERNAME.github.io` (for example `desgumonod.github.io`). Set it to **Public** and click **Create repository**.
3. On the new repo page, click **uploading an existing file**, drag in `index.html` (and this README), then click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then click **Save**.
5. Wait 1–2 minutes, then open `https://YOUR-USERNAME.github.io`.

## Add or swap a video

Videos play straight from Google Drive.

1. In Drive, right-click the video → **Share** → set to **Anyone with the link**.
2. Copy the link. The ID is the long part between `/d/` and `/view`.
3. In `index.html`, find the `WORK` list (or `WIDE` for horizontal videos) and add a row:
   `["PASTE_ID_HERE","Title shown on the card","ugc"],`
   Sections: `anim` (Animation), `ugc` (UGC style), `vsl` (VSL), `pod` (Podcast), `ted` (TED talk).
4. Upload the updated `index.html` to the repo again (it replaces the old one).

Tip: once you have results (ROAS, CTR, spend, views), add them to the card titles or the Klear Labs section. Numbers are what sell an ad portfolio.
