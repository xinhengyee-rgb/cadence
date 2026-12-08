# CADENCE website

Open `index.html` through a web server (or after hosting it). The songs play from the `audio/` folder, so the page needs to be served over `http(s)`, not opened by double-clicking the file.

## NFC sticker links

Each sticker stores one link. Opening the link shows a pop-up player for that song, with its vinyl cover. The visitor taps play (phones do not allow music to start by itself).

| Song | Sticker link |
| --- | --- |
| Series 01 · 01/03 Zest Prelude 晨柑初弦 | `https://YOUR-SITE/?song=zest-prelude` |
| Series 01 · 02/03 Tide Interlude 听潮半阙 | `https://YOUR-SITE/?song=tide-interlude` |
| Series 01 · 03/03 Amber Finale 琥珀余音 | `https://YOUR-SITE/?song=amber-finale` |
| Series 02 · 01/03 Lotus Overture 莲影起调 | `https://YOUR-SITE/?song=lotus-overture` |
| Series 02 · 02/03 Jasmine Serenade 素馨夜曲 | `https://YOUR-SITE/?song=jasmine-serenade` |
| Series 02 · 03/03 Oud Coda 沉香终阙 | `https://YOUR-SITE/?song=oud-coda` |

Replace `YOUR-SITE` with the address where the site is hosted. Write each link to its sticker as a URL record using an NFC writing app (for example NFC Tools).

## Files

- `audio/` holds the six MP3s, named after the song (`zest-prelude.mp3`, and so on).
- `images/` holds the six vinyl covers, the logo and the packaging panels.
- Song titles, instruments, descriptions and accent colours are in the `SONGS` list near the bottom of `index.html`.
- Playback uses [Howler.js](https://github.com/goldfire/howler.js) (MIT licence), loaded from cdnjs with an integrity hash.

## Notes

- Audio mapping used: "Series 1 Fragrant 1/2/3" are Zest Prelude, Tide Interlude, Amber Finale. "Series 2 Fragrant 1/2/3" are Lotus Overture, Jasmine Serenade, Oud Coda. The file lengths match the lengths printed in the brand guideline.
- Century Gothic and KaiTi are used when installed on the visitor's device. Phones without them fall back to a similar geometric sans-serif and a serif Chinese font.
