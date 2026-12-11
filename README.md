# Christmas
Christmas Gift
# A Gift For You: Christmas ASCII Flower Gift

A single-page digital Christmas gift. The person taps a gift box, and ten flower photos play full-screen as colorful ASCII art, one at a time, in random order, forever. Snow falls, Christmas lights twinkle, and slow piano music plays with sleigh bells.

Live page: https://claude.ai/artifact/B27fWnzPNtFuLTDYDrWjpJ
Main file: `flower_gift.html` (one self-contained file, about 0.45 MB, no external images)

## What the person sees

1. **Opening screen:** "Merry Christmas" and a glowing red-and-gold gift box. The screen shows no hint of what is inside.
2. **Tap the gift:** the lid pops off, the sleigh bells jingle, the piano begins, and the first flower fades in.
3. **Slideshow:**
   - Each flower fills the screen as colored ASCII art and changes every **7 seconds**.
   - Order is **random**. Every flower appears once before any repeats, and the loop never stops.
   - **Tap the screen** to jump to the next flower right away.
4. **Extras:**
   - Falling snow and ❄ flakes.
   - A garland of twinkling lights with four swinging ornaments.
   - A flower name and a sweet line for each picture.
   - A signature line: "Merry Christmas, with all my love".
   - ♪ button (mute) and ⛶ button (fullscreen).

## Personalize it with names

Add names to the end of the link:

```
…/artifact/B27fWnzPNtFuLTDYDrWjpJ#to-Aisha-from-Raj
```

- The opening screen becomes "Merry Christmas, Aisha".
- The signature becomes "Merry Christmas! With love, Raj".
- Use letters and digits only, with no spaces. `#to-Aisha` alone also works.

## The ten flowers and captions

| # | Name shown | Line shown |
|---|-----------|-----------|
| 1 | Peach Hibiscus | Soft as a first sunrise. |
| 2 | White Chrysanthemum | Quiet joy, one petal at a time. |
| 3 | Canna Lily | As warm as your smile. |
| 4 | Red Hibiscus | Bold, bright, unforgettable. |
| 5 | Night Jasmine | Tiny stars that bloom for you. |
| 6 | Fallen Blossoms | Even the ground blooms where you walk. |
| 7 | Hibiscus after Rain | Fresh, calm and glowing. |
| 8 | Pink Hibiscus at Night | Lovely even in the dark. |
| 9 | Moonlit Hibiscus | You shine like this. |
| 10 | Red Verbena | A bouquet of little hearts. |

The flower names are best guesses from the photos. Correct any that are wrong.

## How it works

- **Photos to ASCII:** each photo was resized to a grid of about 120 columns (170 for the one landscape photo). Each cell became a character chosen by brightness, with a color boosted for vibrance. The result is stored inside the HTML as text, so the page needs no image files.
- **Drawing:** each flower is drawn once onto a canvas at your screen size, with a soft glow added. Then it is only scaled and faded, which keeps it smooth on phones.
- **Fit to screen:** on phones the art covers the whole screen. On wide screens the whole picture is shown, with a dim copy filling the background.
- **Music:** all sounds are generated live in the browser, so there are no audio files. The piano is made of simple tones with an echo, playing a slow C, Am, F, G chord loop. The sleigh bells are short bursts of high, bell-like tones.
- **Effects:** the snow, lights and ornaments are drawn on a second canvas on top of everything.

## Easy things to change

Open `flower_gift.html` and look in the script near the top:

| What | Where |
|------|-------|
| Time per flower | `MS=7000` (milliseconds) |
| Fade length | `FADE=1400` |
| Captions | the `INFO` list |
| Light colors | `LC` |
| Ornament position, length and color | `ORN` |
| Number of snowflakes | the `90` in the `P.push` loop |
| Music speed | `nt+=.85` (seconds between notes) |

## Notes

- Music starts only after the gift is tapped, because browsers block sound before a tap.
- A fixed link keeps the same page. Changing the photos means regenerating the ASCII data, so ask Claude to do that.
- It works best on a modern phone or desktop browser. Decorations keep animating even if the person has reduced-motion settings on.
