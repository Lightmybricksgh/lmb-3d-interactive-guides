# LMB 3D Interactive Guides

The Light My Bricks interactive 3D building guides and 3D product models, hosted with GitHub Pages.

This folder is in the team's Dropbox (`Products\_3D Interactive Guides`), so anyone on the team can add or update a guide here, and it goes online on its own.

## A folder per set, an export in each folder

Each LEGO set has a folder named after its set number. Inside are its two guides and its 3D product model, exactly as LMB Connect exports them:

```
40898/                      Venetian Water Taxi
  light-and-build/          the Light & Build guide
    index.html, viewer.js, assets/, guide.json, parts.glb, images/
  light-after-build/        the Light After Build guide
    ...
  3d-model/                 the 3D product model, for the product page
    index.html, showcase.js, showcase-engine.js, assets/, model.json, parts.glb, cover.jpg, images/
40896/                      Scully's Lab
  light-and-build/
  light-after-build/
  3d-model/
```

Their links are **all lower case**: `lmb-3d-interactive-guides`. GitHub Pages gives "404" for the repo's name in capitals.

```
https://lightmybricksgh.github.io/lmb-3d-interactive-guides/40898/light-and-build/
https://lightmybricksgh.github.io/lmb-3d-interactive-guides/40898/light-after-build/
https://lightmybricksgh.github.io/lmb-3d-interactive-guides/40898/3d-model/
```

Add `?step=12` to open a guide at a step.

## Adding or updating a guide

1. In LMB Connect's Light & Build (or Light After Build) Instruction Maker, use **Export → Export 3D guide…**.
2. In the folder window, open this folder, then the set's folder (make it with **New folder**, named after the set number, if it's new). Make a **New folder** in it called `light-and-build` or `light-after-build`, select it and export into it. To update a guide, export into its existing folder.
3. That's all: it goes to GitHub on its own (below), and is live a few minutes later.

## Adding or updating a 3D product model

The `3d-model` folder is what the product page shows: the finished set to turn, zoom, light up and step through.

1. In LMB Connect, open the set's project and use **File → Export 3D Product Model…**.
2. In its window, set the cover angle, look, lights and starting step in the preview, check the LMB parts' descriptions, and click **Export…**.
3. It suggests `<set number>\3d-model` in this folder. Make that folder with **New folder** if it's new, select it and export into it. To update a model, export into its existing folder.
4. The window then shows the code for the product page (with **Copy the code**), using the lower-case link above. In Shopify, paste it into a **Custom Liquid** block on the product template.

Please don't put anything else here (working files, drafts): everything in this folder is published.

## Pushed on its own

Will's computer watches this folder and does the publishing: when a guide is added or changed (by anyone, once Dropbox has synced it), it waits until the export has finished (nothing changing for a minute), then commits and pushes it to GitHub. So a guide goes online when Will's computer is on and has synced it.

The watcher and Git's own files live on Will's computer, outside Dropbox, in `C:\Users\User\code\LMB-3D-Interactive-Guides` (Dropbox syncing Git's files between computers can break them): `auto-push.ps1` there is started, hidden, at logon by the scheduled task **LMB guides auto-push**, which also checks every 5 minutes that it's still running. What it did is in `%LOCALAPPDATA%\LMB\guides-auto-push.log`. If a push fails (no internet), it tries again every 20 seconds.

## Notes

- `.nojekyll` makes GitHub Pages serve every file as it is. Keep it.
- Everything here is public once pushed: only customer guides and product models.
- About 8 to 18 MB a guide or model; GitHub Pages allows a 1 GB site.
