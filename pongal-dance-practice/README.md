# Pongal Dance Practice

A gamified, shareable dance practice page.

## What it does

- One tab per practice video.
- Step-based levels that are always open — no locking.
- Smaller loopable parts inside each level.
- Progressive combos and checkpoints that merge earlier sections.
- Loop repeats, pause between loops, mirror mode, and 0.5× / 0.75× / 1× speeds.
- Speed stars: 1 star at 0.5×, 2 stars at 0.75×, 3 stars at full speed.
- Stars, XP, loop count, and badges saved in each dancer's own browser.

## Sharing safely

Do not commit family practice videos to this public repository.

1. Upload each practice video to YouTube as **Unlisted**, with embedding allowed.
2. Make sure everyone appearing in the video is okay with unlisted-link sharing.
3. Open the published page, expand **Video setup for sharing**, paste the unlisted link, and choose **Make share link**.
4. Send the generated link to the dance group.

The generated link contains the unlisted video ID as a query parameter, for example `?v1=VIDEO_ID`. Anyone with that page link can watch the embedded video and could forward it, just like an unlisted YouTube link.

For local preview only, `video1.mp4` and `video2.mp4` can sit beside `index.html`. They are ignored by Git and must not be published in the public repo.

## Adding another video

In `index.html`, copy the object inside `VIDEOS`, then update:

- `id` and `title`
- `youtubeId` or `localSrc`
- `parts`
- `levels`
- `nodes` for the suggested level/combo/checkpoint path

Query parameters follow tab order: `?v1=...`, `?v2=...`, and so on.

## Publishing with GitHub Pages

Publish the repository's `main` branch from the root folder in **Settings → Pages**. The page is a single static `index.html`; no build step is needed.
