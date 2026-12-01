# aiometadata-nuvio-assets

A collection of pure-vector SVG assets (`viewBox`-only), WebP renders (`static`, `static-lossless`, `animated`, `logo`), and `60 FPS` 10-bit AV1 MP4 animated covers built for **AIOMetadata**, **Nuvio**, and general community use.

## Structure

```text
aiometadata-nuvio-assets/
├── platforms/
│   └── <slug>/                       # e.g. netflix, apple-tv, hbo-max, roku
│       ├── covers/
│       │   ├── landscape/            # 1920×1080 (viewBox 1280×720)
│       │   ├── portrait/             # 900×1350  (viewBox 600×900)
│       │   └── square/               # 1080×1080 (viewBox 720×720)
│       │       ├── static.svg
│       │       ├── static.webp       # -q:v 98
│       │       ├── static-lossless.webp
│       │       ├── animated.svg
│       │       ├── animated.webp     # 30 FPS, -q:v 90
│       │       └── animated.mp4      # 60 FPS 10-bit AV1, RF 28
│       ├── intro/                    # animated SVG intros
│       └── logo/                     # tight-cropped pure-vector brand logos
└── providers/
    └── <slug>/                       # e.g. imdb, trakt, tmdb, letterboxd
        └── {dark,light}/
            ├── covers/{landscape,portrait,square}/
            └── logo/
                ├── logo.svg          # viewBox 24×24
                └── logo.webp         # 1080×1080 lossless RGBA
```

## Supported Slugs

### Platforms (`platforms/`)
`amc-plus`, `apple-tv`, `canal-plus`, `crave`, `criterion-channel`, `crunchyroll`, `curiosity-stream`, `discovery-plus`, `disney-plus`, `hbo`, `hbo-max`, `hulu`, `max`, `mgm-plus`, `mubi`, `netflix`, `paramount-plus`, `peacock`, `plex`, `pluto-tv`, `prime-video`, `roku`, `showtime`, `shudder`, `skyshowtime`, `starz`, `tubi`, `youtube-originals`

### Providers (`providers/`)
`imdb`, `letterboxd`, `lumieredb`, `mdblist`, `metacritic`, `rotten-tomatoes`, `simkl`, `thetvdb`, `tmdb`, `trakt`

## Direct CDN URLs (jsDelivr)

Pin a release tag (e.g. `@v1.0.0`) to bypass `@main` CDN caching:

```text
https://cdn.jsdelivr.net/gh/aBrihoum/aiometadata-nuvio-assets@v1.0.0/providers/trakt/dark/logo/logo.svg
https://cdn.jsdelivr.net/gh/aBrihoum/aiometadata-nuvio-assets@v1.0.0/providers/trakt/dark/logo/logo.webp
https://cdn.jsdelivr.net/gh/aBrihoum/aiometadata-nuvio-assets@v1.0.0/platforms/peacock/covers/landscape/static.webp
https://cdn.jsdelivr.net/gh/aBrihoum/aiometadata-nuvio-assets@v1.0.0/platforms/mubi/covers/portrait/animated.webp
https://cdn.jsdelivr.net/gh/aBrihoum/aiometadata-nuvio-assets@v1.0.0/platforms/apple-tv/covers/landscape/animated.mp4
```
