# Website media: screenshots and videos

Every picture and video on the Releasy landing page (`releasy/index.html`), numbered (44 in total).

The screenshots and clips use four songs by Legendary: *Don't Know Where* (two covers), *Rose At Twilight*, *A Real Good Time* and *Like It Was Yesterday*. The audio behind the waveforms is a stand-in, and the lyrics in the Lyrics screenshot and clip (numbers 3 and 44) are placeholder lines, not the real lyrics. The diagram (numbers 13 to 18) uses one project, the same as the YouTube clip (number 12): *Don't Know Where* with the forest cover in the Night drive look, dots in mixed shapes (sparkle, cross, heart, crown) with the audio delay at 80. Number 13 is the plain cover file (the input); 14 to 18 are the same 8 seconds of that project in each format, playing in step on the page.
To swap one, replace the file with a new one **of the same name and shape** (the aspect ratio in the list),
or give it a new name and change that name in `releasy/index.html` (search for the file name).
A new name is the safer choice: browsers may keep showing the old file from their cache.

Paths are relative to `releasy/`.

## Screenshots of the app (`img/`)

All are 2884 × 1864 (shown at 1442 × 932, ratio 1442:932), with a Windows-style title bar 60 px high at the top.
Each one also has two smaller copies for phones and normal screens: `name-720.webp` (720 × 466) and `name-1442.webp` (1442 × 932).
When you swap a screenshot, make those two again too (see the end of this file), or the page keeps showing the old picture on most screens.

| # | File | Where it shows |
|---|------|----------------|
| 1 | `img/looks-v6.webp` | Hero (the 3D tilting screenshot at the top), and the tour, step 3 "Choose a look". Shows: Dark theme, *Rose At Twilight*, Gold record look. |
| 2 | `img/editor-v6.webp` | "Check every format" (See it in action), and the tour, steps 1 and 2. Shows: Sunset theme, *A Real Good Time* in plastic wrap 5 with case stickers, 16:9. |
| 3 | `img/lyrics-v6.webp` | "Time your lyrics" (See it in action), and the tour, step 6. Shows: Light theme, *Don't Know Where*. |
| 4 | `img/planner-v6.webp` | "Plan the whole rollout" (See it in action), and the tour, step 7. Shows: Forest theme, *Like It Was Yesterday*. |
| 5 | `img/export-v6.webp` | "Export everything in one go" (See it in action), and the tour, step 8. Shows: Rose theme, *Rose At Twilight*. |
| 6 | `img/tour-oled-v6.webp` | The tour, step 4 "Switch formats" (OLED theme, 4:5 format). Shows: *Don't Know Where* (forest cover), dots in mixed shapes with audio delay. |
| 7 | `img/tour-look-v6.webp` | The tour, step 5 "Match your mood". Shows: Lavender fields theme, *Like It Was Yesterday* on a CD, 16:9. |

The tour zooms into and highlights parts of screenshots 1 to 7. Those spots are numbers in `releasy/index.html`
(search for `var S=[`): `v` is the point it zooms to and `h` the highlight boxes, as x, y, width, height in 1442 × 932 pixels
(the title bar included). If a new screenshot has a different layout, update those numbers.

## Videos and pictures made with the app (`media/`)

Videos are silent MP4 (H.264). Each video has a poster picture with the same name and `.webp`, shown before it plays.

### Made with Releasy (the showcase under the formats strip)

| # | File | Shape | Where it shows |
|---|------|-------|----------------|
| 8 | `media/sc-reels.mp4` + `.webp` | 9:16 (540 × 960) | 9:16 clip (Shorts, Reels, TikTok) |
| 9 | `media/sc-igfeed.mp4` + `.webp` | 4:5 (540 × 676) | 4:5 Instagram feed clip |
| 10 | `media/sc-canvas.mp4` + `.webp` | 9:16 (540 × 960) | Spotify Canvas clip |
| 11 | `media/sc-custom.mp4` + `.webp` | 1:1 (540 × 540) | Custom size clip |
| 12 | `media/sc-yt.mp4` + `.webp` | 16:9 (960 × 540) | "And the full song for YouTube" |

### One track in, a whole release package out

| # | File | Shape | Where it shows |
|---|------|-------|----------------|
| 13 | `media/art-card.webp` | square (420 × 420) | The cover on the left of the diagram |
| 14 | `media/fmt-yt.mp4` + `.webp` | 16:9 (960 × 540) | 16:9 YouTube |
| 15 | `media/fmt-reels.mp4` + `.webp` | 9:16 (360 × 640) | 9:16 Shorts, Reels, TikTok |
| 16 | `media/fmt-igfeed.mp4` + `.webp` | 4:5 (432 × 540) | 4:5 IG feed |
| 17 | `media/fmt-canvas.mp4` + `.webp` | 9:16 (360 × 640) | Canvas |
| 18 | `media/fmt-custom.mp4` + `.webp` | 1:1 (540 × 540) | Custom |

### Pick a look (the look switcher)

Each picture shows twice: big on the left and as a button. 9:16, 540 × 960. The look name is written next to it in `index.html`.

| # | File | Look |
|---|------|------|
| 19 | `media/look-0.webp` | Night drive |
| 20 | `media/look-12.webp` | Hyperdrive |
| 21 | `media/look-4.webp` | Sparkle grid |
| 22 | `media/look-9.webp` | Royal |
| 23 | `media/look-8.webp` | Neon outline |
| 24 | `media/look-1.webp` | Jewel case |
| 25 | `media/look-5.webp` | Heartbeat |
| 26 | `media/look-15.webp` | Sunset CD |

### Ten ways to frame your cover

One stage that steps through the frames (about every 2.4 s, or by clicking a name). Rose At Twilight stays in exactly the same place and size in every picture; only the frame around it changes. Each picture was rendered by the app on a black and a white background, cut out, scaled so the art matches the plain card, and placed on one shared dark background. CD, LP record and cartridge are left out because they turn or crop the art. Landscape, 1380 × 1000 (plus a 720 wide copy, `-720`).

| # | File | Frame |
|---|------|-------|
| 27 | `media/fs-card.webp` + `-720` | Card |
| 28 | `media/fs-glow.webp` + `-720` | Glow frame |
| 29 | `media/fs-frame.webp` + `-720` | Gallery frame |
| 30 | `media/fs-polaroid.webp` + `-720` | Polaroid |
| 31 | `media/fs-reflect.webp` + `-720` | Reflection |
| 32 | `media/fs-vinyl.webp` + `-720` | Vinyl and sleeve |
| 33 | `media/fs-case1.webp` + `-720` | Jewel case (Case 1, no disc) |
| 34 | `media/fs-wrap2.webp` + `-720` | Plastic wrap (Wrap 2) |
| 35 | `media/fs-wrap8.webp` + `-720` | Scratched film (Wrap 8) |
| 36 | `media/fs-wrap5.webp` + `-720` | Wrap and stickers (Wrap 5, NEW, $9.80, HOT!) |

### Backgrounds and stickers

| # | File | Shape | Where it shows |
|---|------|-------|----------------|
| 37 | `media/bg-stars.mp4` + `.webp` | square (360 × 360) | Starfield warp |
| 38 | `media/bg-halftone.mp4` + `.webp` | square | Halftone pulse |
| 39 | `media/bg-rays.mp4` + `.webp` | square | Light rays |
| 40 | `media/bg-ripples.mp4` + `.webp` | square | Ripples |
| 41 | `media/bg-plasma.mp4` + `.webp` | square | Plasma |
| 42 | `media/bg-waves.mp4` + `.webp` | square | Waves |
| 43 | `media/stickers.webp` | 9:16 (540 × 960) | "Stickers, tinted to match" |

### Lyrics

| # | File | Shape | Where it shows |
|---|------|-------|----------------|
| 44 | `media/lyrics.mp4` + `.webp` | 16:9 (960 × 540) | "Lyrics, right on the beat" |

## Making the smaller screenshot copies

With Python and Pillow installed, run this in the `releasy/img` folder (change the name):

```
python -c "from PIL import Image; n='looks-v6'; im=Image.open(n+'.webp').convert('RGB'); [im.resize((w,round(w*932/1442)),Image.LANCZOS).save(n+'-%d.webp'%w,quality=84) for w in (720,1442)]"
```

A video's poster can be its first frame:

```
ffmpeg -i sc-reels.mp4 -frames:v 1 -q:v 80 sc-reels.webp
```
