# RB Studios website (rbstudios.ch)

Roland Bibaj's photography and music site. It is served by GitHub Pages from `main` (see `CNAME`). One page: `index.html`, with all images in `img/`.

## Adding photos (the usual request)

Roland sends photos in the chat and says "add to website". Then:

1. Convert each photo to WebP with Pillow: landscape 1200 px wide, portrait or square 960 px wide, quality about 84 (go lower, around 74, if a file comes out over 350 KB). Apply the EXIF rotation first. Crop away any phone or Instagram UI if it is a screenshot.
2. Name the files with the next free numbers in `img/` (`24.webp`, `25.webp`, …).
3. Add one `<figure>` per photo at the **top** of `<div class="gal" id="gal">`, newest first, in the same format as the existing ones:
   `<figure data-cat="CAT"><button class="pr" type="button" aria-label="Foto öffnen: ALT"><img loading="lazy" src="img/NN.webp" alt="ALT" width="W" height="H" decoding="async"></button><figcaption><span data-en="EN">DE</span><span data-en="EN">DE</span></figcaption></figure>`
   - `CAT` is one of `portraits` (Menschen), `nature` (Natur), `city` (Stadt), `cars` (Cars), `products` (Produkte). A room with no photos outside "Aktuell" stays hidden until it has some.
   - Captions are German with an English `data-en`. Don't guess exact places: name a place only if Roland says it or it is unmistakable, and tell him so.
   - `width`/`height` are the real pixel size of the WebP.
   - Every photo carries the RB seal in its bottom-right corner (white on dark corners, dark on bright ones). Stamp new photos the same way before saving: render `img/mark-white.svg` to a transparent PNG, size the seal at 8.5% of the photo's short side with a 3.5% margin (see `watermark.py` in Claude's working folder if it is still there; otherwise rebuild it from this description).
4. Check the page loads without script errors, then commit and push to `main`. The site updates a minute or two later.

The photography page is a white-walled gallery. The script hangs the first 6 figures of `#gal` in room "Aktuell" and every other figure in its subject's room (Menschen, Natur, Stadt, Cars, Produkte), numbers them Nº 01, 02 … and frames them. So a new photo at the top shows up first in "Aktuell", and the oldest one there moves into its own room by itself. Room counts and numbers update by themselves.

## Notes

- Fonts load from Google Fonts. Everything else is in this repository.
- The page still contains dormant login and upload code (`MODE='static'` turns it off and hides the Login link). GitHub Pages cannot run PHP, so uploads are done by adding files here.
- The intro is a camera aperture: an SVG of six blades (`#intro .bl`) that the script turns open (`openIris`), with the RB seal and name animated in CSS before it.
- The start screen is two rooms: the bright gallery (Fotografie, `#hp`) and the dark studio (Musik, `#hm`). They sit side by side on wide screens and one above the other on phones (`max-aspect-ratio:4/5`). On phones the gallery room takes 60% of the height (`seamStart()` in the script, `--s:60` in CSS), the framed photo is sized in `svh` so it never reaches the line between the rooms, the RB seal badge is hidden, and the record sits centred with a still tonearm. The badge never spins. Its framed slideshow (`#hp .sl`) and the one on the photography page (`#hero .sl`) must list the same photos in the same order. Each slide needs its real `width`/`height`: the frame takes that shape (portrait stays portrait, landscape stays landscape) and changes smoothly between slides. Never crop a photo into a frame of the other orientation.
- Photography page order: entrance, mural "Blaue Stunde" (13), gallery rooms, mural "Der weisse Wolf" (15), "Über mich" (`#ueber`), mural "Schneefall" (22), shooting offers, steps, call to action. Murals (`.mural`) are full-width wall prints, uncropped, with a 1200 px file plus a 2400 px `-xl` file in `srcset` (made from the original upload, watermarked). Only wide (landscape) photos work as murals. The about text uses only facts Roland has given; replace the lens photo there with a portrait of him when he sends one.
- Impressum & Datenschutz open from the footer (`#im`). The Impressum still lacks Roland's street address: add it when he gives it. If a new outside service is added (fonts, embeds, analytics), add it to the privacy text.
- Music page: the Spotify artist player loads only when tapped (`#spl`), for privacy and speed.
- `img/og.jpg` (1200×630) is the picture shown when the link is shared.
