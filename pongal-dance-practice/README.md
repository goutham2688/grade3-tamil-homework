# Pongal Dance Practice

A gamified, shareable dance practice page.

## What it does

- Separate tab for each video, with a sticky tab bar; inside each tab the video stays visible while scrolling every level, combo, checkpoint, and small part for that video.
- Step-based levels that are always open — no locking.
- Smaller loopable parts inside each level.
- Progressive combos and checkpoints that merge earlier sections.
- Loop repeats, pause between loops, mirror mode, and 0.5× / 0.75× / 1× speeds.
- Speed stars: 1 star at 0.5×, 2 stars at 0.75×, 3 stars at full speed.
- Stars, XP, loop count, and badges saved in each dancer's own browser.
- TV mode with full screen, larger controls, strong focus highlight, arrow-key/remote navigation, media play/pause keys, number keys 1–5 for levels, 0 for Final Boss, and Channel +/− to move through the level path. Add `?tv=1` to the page link to start in TV mode.

## Videos in the repo

`video1.mp4` and `video2.mp4` live beside `index.html` and are served by GitHub Pages. The page loops timestamp ranges from each whole video, so level clips do not need to be split or duplicated for combos.

This repository is public, so the videos are public too. Only add a video here if everyone appearing in it is okay with that.

## Adding another video

1. Add the new MP4 beside `index.html` (for example, `video3.mp4`). A web-ready H.264/AAC MP4 with fast-start metadata loads best.
2. In `index.html`, copy an object inside `VIDEOS`, then update:
   - `id` and `title`
   - `localSrc`
   - `parts`
   - `levels`
   - `nodes` for the suggested level/combo/checkpoint path

## Publishing with GitHub Pages

Publish the repository's `main` branch from the root folder in **Settings → Pages**. The page is static; no build step is needed.
