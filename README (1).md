# RECAP

A dark, cinematic streaming homepage for church video — series, sermons, and a featured hero, all pulled from YouTube. No backend, no build step, no API key. It's a single HTML file.

![no build step](https://img.shields.io/badge/build-none-brightgreen) ![no API key](https://img.shields.io/badge/API%20key-not%20required-brightgreen)

## What it does

- **Autoplaying hero video** at the top of the page (a local `.mp4`, not YouTube)
- **Series rows** — each series shows as a single poster tile. Clicking one pops open a Netflix-style detail view: banner image, description, and the full episode list underneath
- **Fullscreen playback** — tapping any episode opens a true fullscreen YouTube player, closes on Esc or the ✕
- **Shuffled episode order** within each series on every page load, so the homepage doesn't feel static
- **Fully responsive** — horizontal-scroll rows with touch/swipe on mobile, the series modal becomes a bottom sheet on small screens
- Streams directly from YouTube's embed player — nothing is downloaded or stored server-side

## Getting started

1. Download `church-watch.html` and `hero-video.mp4`
2. Keep them in the **same folder**
3. Open `church-watch.html` in a browser, or upload both files to any static host (GitHub Pages, Netlify, a church website's file manager, etc.)

That's it — no `npm install`, no server, no configuration.

## Adding or editing videos

Everything lives in one array near the top of the `<script>` tag in `church-watch.html`:

```js
const ROWS = [
  {
    title: "Seek Him",
    type: "series",
    description: "A series on drawing near to God...",
    videos: [
      { id: "MNqIULROiBw", title: "Closer Than You Think" },
      { id: "MO1lA6duCns", title: "Satan's Devices To Outwit Us" },
      // ...
    ]
  },
  // more series...
];
```

- **`id`** — the YouTube video ID (the part after `watch?v=` in any YouTube URL)
- **`title`** — episode title, shown in the series detail list
- **`description`** — shown in the series banner when the tile is clicked
- Add a new series by copying one of the existing objects and changing `title`, `description`, and `videos`
- Episode order within `videos` is preserved (used for "Episode 1," "Episode 2," etc.) — only shuffled for display feel, not renumbered

## Changing the hero video

Replace `hero-video.mp4` with any other `.mp4` file, **keeping the same filename**. No code changes needed. The hero autoplays muted and loops by design (browsers block autoplay with sound).

## Tech

Plain HTML, CSS, and vanilla JavaScript — no framework, no dependencies, no package manager. Video playback uses YouTube's `youtube-nocookie.com` embed domain and the standard HTML5 `<video>` tag for the hero.

## Notes

- Autoplay requires the hero video to be muted — this is a browser policy, not a limitation of this project
- Fullscreen requires a user click to trigger (also a browser policy) — already how the play buttons are wired
- Currently: 12 series, 50+ episodes
