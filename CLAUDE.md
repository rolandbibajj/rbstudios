# RB Studios website (rbstudios.ch)

Roland Bibaj's photography and music site. It is served by GitHub Pages from `main` (see `CNAME`). One page: `index.html`, with all images in `img/`.

## Adding photos (the usual request)

Roland sends photos in the chat and says "add to website". Then:

1. Convert each photo to WebP with Pillow: landscape 1200 px wide, portrait or square 960 px wide, quality about 84 (go lower, around 74, if a file comes out over 350 KB). Apply the EXIF rotation first. Crop away any phone or Instagram UI if it is a screenshot.
2. Name the files with the next free numbers in `img/` (`24.webp`, `25.webp`, …).
3. Add one `<figure>` per photo inside `<div class="gal" id="gal">`, in the room it belongs to, at the place where it fits that room's sequence (rooms tell a story, see below), in the same format as the existing ones:
   `<figure data-cat="CAT"><button class="pr" type="button" aria-label="Foto öffnen: ALT"><img loading="lazy" src="img/NN.webp" alt="ALT" width="W" height="H" decoding="async"></button><figcaption><span data-en="EN">DE</span><span data-en="EN">DE</span></figcaption></figure>`
   - `CAT` is one of `portraits` (Menschen), `family` (Familie & Feste), `nature` (Natur), `animals` (Tiere), `city` (Stadt), `travel` (Reisen), `cars` (Autos & Strassen), `products` (Produkte). A room with no works stays hidden.
   - Captions: first span is the title (short, like a museum label; a series is numbered, e.g. "Taufe I", "Taufe II"), second span the place or genre. German with an English `data-en`. Don't guess exact places: name a place only if Roland says it or it is unmistakable, and tell him so.
   - `width`/`height` are the real pixel size of the WebP.
   - Every photo carries the RB seal in its bottom-right corner (white on dark corners, dark on bright ones). Stamp new photos the same way before saving: render `img/mark-white.svg` to a transparent PNG, size the seal at 8.5% of the photo's short side with a 3.5% margin (see `watermark.py` in Claude's working folder if it is still there; otherwise rebuild it from this description).
   - Curate: when two photos are the same shot or just different edits, keep only the better one. Leave out photos that are soft or weak (Roland asked for this). Delete files that are no longer used; git history keeps them.
4. Check the page loads without script errors, then commit and push to `main`. The site updates a minute or two later.

The photography page is a white-walled gallery in eight themed rooms (`ROOMS` in the script: id, name DE/EN, wall text DE/EN). The script hangs every figure of `#gal` in the room of its `data-cat`, in HTML order, numbers all works Nº 01, 02 … across the rooms and frames them. Room order and texts: Menschen, Familie & Feste, Natur (from the peaks to close-ups), Tiere, Stadt (golden afternoon to night), Reisen, Autos & Strassen, Produkte. Room counts update by themselves.

A room can open with a big wall print (Wandbild): `<section class="mural" data-room="CAT" data-at="start">` inside `#gal` (Natur and Autos & Strassen also close with one, `data-at="end"`). Only very sharp landscape photos become Wandbilder (check them at 2400 px): a 1200 px file plus a 2400 px `-xl` file in `srcset`, made from the original upload and watermarked. Wandbilder are uncropped, numbered, and open in the lightbox. Current ones: Zu zweit (30), Erste Begegnung (34), Gipfel in den Wolken (47) and Tau (31, closing Natur), Der weisse Wolf (15), Im Licht (53, Audi) and Kehre (52, closing Autos & Strassen). "Blaue Stunde" (13) hangs on its own between the entrance and the gallery.

## Prices (Preise)

All 20 offers live in one object, `OFFERS`, at the top of the booking part of the script (search for `PREISE`). Change a price, a text or an inclusion there and it updates everywhere: the price lists, the info windows, the booking form (package picker, summary, estimates) and the WhatsApp/email text, plus the offers in the JSON-LD for search engines.
- Each item: `name`, `price`, optional `from:true` (shown as "Ab"), `unit:'hour'|'image'`, `hours:{min,max}`, `minOrder`, `when:'delivery'` (online work: delivery date instead of an appointment), `desc`, `fit` (Geeignet für), `inc` (or `groups` for the Artist Package), `notes`, `btn`. Every text is `{de,en}`; German uses Swiss spelling (ss, never ß).
- Notes can use `{minDur}`, `{minTotal}`, `{minOrder}`, `{extraImage}` and `{price:ID}` so prices are never typed twice.
- Categories and order are in `OFFERS.sections`; the Artist Package (`OFFERS.signature`) shows on both pages; "Gut zu wissen" is `OFFERS.sections.photo.good`.
- Rows show only name, price and the glowing ⓘ. A tap opens the info window (`#pi`: glass modal on desktop, bottom sheet that swipes down on phones). Its button closes it and opens the booking form with that package selected.
- "Preise" in the page bar (`#pnp`) scrolls to the price list of the page you are on.
- Careful with class names: the page already uses `.ic` (intro), `.vis` (old music cards) and `.ib` (lightbox buttons).

## Notes

- Fonts load from Google Fonts. Everything else is in this repository.
- The page still contains dormant login and upload code (`MODE='static'` turns it off and hides the Login link). GitHub Pages cannot run PHP, so uploads are done by adding files here.
- The intro is a camera aperture: an SVG of six blades (`#intro .bl`) that the script turns open (`openIris`), with the RB seal and name animated in CSS before it.
- The start screen is two rooms: the bright gallery (Fotografie, `#hp`) and the dark studio (Musik, `#hm`). They sit side by side on wide screens and one above the other on phones (`max-aspect-ratio:4/5`). On phones the gallery room takes 60% of the height (`seamStart()` in the script, `--s:60` in CSS), the framed photo is sized in `svh` so it never reaches the line between the rooms, the RB seal badge is hidden, and the record sits centred with a still tonearm. The badge never spins. Its framed slideshow (`#hp .sl`) and the one on the photography page (`#hero .sl`) must list the same photos in the same order. Each slide needs its real `width`/`height`: the frame takes that shape (portrait stays portrait, landscape stays landscape) and changes smoothly between slides. Never crop a photo into a frame of the other orientation.
- Photography page order: entrance, Wandbild "Blaue Stunde" (13), gallery rooms (with their Wandbilder), "Über mich" (`#ueber`, with Roland's portrait), prices (`#preise-ph`), steps, call to action. Music page: entrance, prices (`#preise-mu`), Reinhören, steps, call to action. The about text uses only facts Roland has given. Its photo is Roland himself (56, old-town portrait); the same shoot is not repeated in the gallery.
- Impressum & Datenschutz open from the footer (`#im`). The Impressum still lacks Roland's street address: add it when he gives it. If a new outside service is added (fonts, embeds, analytics), add it to the privacy text.
- Music page: the Spotify artist player loads only when tapped (`#spl`), for privacy and speed.
- `img/og.jpg` (1200×630) is the picture shown when the link is shared.
