# visual256

Turn a 256-bit checksum into a small picture people can recognize and compare at a glance, and a
512-bit checksum into a numbered pair of them.

> **Development version 0.1.** The bit layout, themes and drawings may still change. Every
> change stays at 0.1 until the first release, so badges are not yet stable between commits.

The first style is the **Netrunner ID**: a 256 × 128 badge with a portrait, a two-word handle, a
status chip, signal bars, 12 printed characters on colored chips and 10 detail cells. The portrait
is one of 256 subjects in 23 kinds, from android heads, animals and vehicles to flags, road signs,
game icons and single characters. The badge bits
pick one of eight themes, 4 dark and 4 light, each with its own background hue, pattern, fonts and
palette, and a background gradient (theme color into one of 8 hues, or that hue from light to dark)
in one of four directions:

| | | | |
|---|---|---|---|
| ![cyberpunk](docs/examples/cyberpunk.svg)<br>Cyberpunk · `release-1.2.tar.gz` | ![daylight](docs/examples/daylight.svg)<br>Daylight · `release-1.0.tar.gz` | ![paper](docs/examples/paper.svg)<br>Paper · `release-1.15.tar.gz` | ![blueprint](docs/examples/blueprint.svg)<br>Blueprint · `release-1.17.tar.gz` |
| ![candy](docs/examples/candy.svg)<br>Candy · `release-1.23.tar.gz` | ![mint](docs/examples/mint.svg)<br>Mint · `release-1.6.tar.gz` | ![ember](docs/examples/ember.svg)<br>Ember · `release-1.9.tar.gz` | ![jungle](docs/examples/jungle.svg)<br>Jungle · `release-1.1.tar.gz` |

Each example is the real SHA-256 badge of the file name shown. A second style, the flat
[Document badge](#document-style), is made for engineering documents.

## Install

```bash
pip install "visual256[all] @ git+https://github.com/xTheBearx/visual256"
```

The core package needs only `fonttools`. The extras add output formats:

| Extra | Adds | Uses |
|---|---|---|
| `png` | PNG output | `resvg-py` |
| `pdf` | PDF output (no neon glow) | `cairosvg` |
| `all` | both | |

## Command line

```bash
visual256 release.tar.gz --format svg,png --width 256
```

```bash
visual256 --text "hello" --algo sha512 --format svg
```

```bash
visual256 release.tar.gz --salt "my-project" --format svg
```

```bash
visual256 --hex 5a725ab992a13c91274e2cc90248be7fe397a725a8a530ea09312bbd5d78e18e --format describe,words
```

```bash
visual256 drawing.pdf --style document --format svg,pdf
```

Formats: `svg`, `png`, `pdf`, `datauri`, `html` (an `<img>` tag), `words` (24-word spoken backup)
and `describe` (every feature in plain language). Files are written next to the input, or to the
path given with `-o` (without extension).

`--salt TEXT` (file and `--text` input only, not `--hex`) mixes a text string into the file's or
text's checksum before the badge is drawn, via HMAC with the salt as key. The same object gets a
different checksum, and so a different-looking badge, under a different salt; the spoken backup
and the hex shown on the badge are of that salted checksum, not the original one.

## Python

```python
from visual256 import Badge

badge = Badge.from_file("release.tar.gz")   # or from_text, from_hex, from_bytes
badge = Badge.from_file("release.tar.gz", salt="my-project")  # same file, different badge
svg = badge.svg(width=256)                   # str
png = badge.png(width=512)                   # bytes, needs resvg-py
tag = badge.html_img()                       # <img> with an embedded SVG, 256 × 128
words = badge.mnemonic()                     # [[24 BIP-39 words]] per 256-bit part
for bits, label, value in badge.describe()[0]:
    print(bits, label, value)
```

`badge.parts` holds the mixed badge bits (`visual256.mix(checksum)`). `visual256.decode(bits)`
returns a badge's `Features`; `visual256.encode(features)` turns them back into the same 32 bytes.
Every constructor takes `style="document"` for the [Document badge](#document-style); its
counterparts live in `visual256.document` (`doc_mix`, `doc_decode`, `doc_encode`).

## How a checksum becomes a badge

**1. Mixing.** The checksum is not drawn directly. Each badge shows
`SHA-256("visual256/netrunner/0.1" || part number || whole checksum)`. Flipping any single bit of
the checksum changes about half of the badge bits, so the new badge looks unrelated: usually a
different theme, layout, face and handle. Two different checksums give different badges unless
SHA-256 itself collides. The picture is a fingerprint and cannot be turned back into the
checksum; the spoken backup below encodes the checksum itself.

**2. Drawing.** The 256 badge bits are read most significant first.

| Bits | Feature | Values |
|---|---|---|
| 0–2 | Theme | 8 looks: background, pattern, fonts and the 16-color palette |
| 3–4 | Background gradient | left to right, top to bottom, diagonal or radial |
| 5 | Gradient tone | theme color into the hue, or the hue from light to dark |
| 6–8 | Gradient color | red, orange, yellow, green, cyan, blue, violet or magenta |
| 9–11 | Card layout | 8 arrangements of face, handle, bars, chips and detail |
| 12–13 | Detail display | tiles, gems, hex pairs or arrows |
| 14–15 | Frame corners | which corners of the frame are cut |
| 16–17 | Frame style | single, double, dashed or corner brackets |
| 18–19 | Bar style | segmented, solid, lollipops or chevrons |
| 20–23 | Frame color | frame and dividers |
| 24–27 | Visor color | visor, lit windows, eyes, blooms and fill patterns |
| 28–31 | Trim color | outlines, roofs, doors, mouths, marks and decal |
| 32–35 | Accent color | signal bars and handle effects |
| 36–43 | Subject | 256 subjects in 23 kinds (listed below) |
| 44–46 | Subject detail A | visor, windows, eyes, blooms, or a fill pattern (8 each) |
| 47–49 | Subject detail B | mouth, door, nose, trail, pot, companion, serving, gear or backdrop (8 each) |
| 50–51 | Subject detail C | head mod, roof add-on, accessory, visitor, wall item, topper, motion or effect (4 each) |
| 52–55 | Subject symbol | decal, sign, mark, emblem, label or badge (16 symbols) |
| 56–57 | Subject detail D | cheeks, grounds, markings, livery, ground extras, floor, side item, pitch or base (4 each) |
| 58–60 | Status word | one of 8 words |
| 61–64 | Status color | status chip |
| 65–66 | Handle style | clean, horizontal split, inverted or boxed |
| 67–77 | Handle word 1 | BIP-39 word, 1 of 2048 |
| 78–88 | Handle word 2 | BIP-39 word, 1 of 2048 |
| 89–103 | Signal bars | 5 bars, 1–8 levels each |
| 104–115 | Chip colors | 3 chips, 16 theme colors each |
| 116–175 | Characters | 12 characters, 4 per chip |
| 176–255 | Detail cells | 10 cells, one badge byte each |

The first 89 bits are headline features people remember. The other 167 bits are detail for a
careful side-by-side check. Detail elements are kept large on purpose: each detail cell carries a
whole byte through color, shape and fill instead of many tiny marks. Every badge bit is drawn:
`encode(decode(bits)) == bits`.

**Characters** use a 32-letter alphabet with no I, O, 0 or 1: `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`.

**Detail displays** draw each byte as one of:

- **tiles**: a colored tile (high 4 bits) with a symbol (low 4 bits)
- **gems**: a colored shape; color (4 bits) × circle, square, triangle or diamond × solid, outline,
  dotted or half-filled
- **hex pairs**: two hex digits on a seven-segment display
- **arrows**: 8 directions × 16 colors × solid or outline

**Subjects.** Bits 36–43 pick the portrait from 256 subjects in 23 kinds:

- 3 android heads: wide, bucket, skull
- 10 buildings: house, skyscraper, castle, pagoda, observatory, lighthouse, factory, temple, windmill,
  needle tower
- 10 animals: cat, dog, rabbit, fox, owl, mouse, frog, penguin, lion, panda
- 10 vehicles: car, bus, bicycle, locomotive, sailboat, submarine, helicopter, hot-air balloon, rocket,
  flying saucer
- 10 plants: pine, oak, palm, cactus, sunflower, bonsai, fern, bamboo, cherry blossom, lotus
- 8 pieces of furniture: armchair, sofa, bed, bookshelf, grandfather clock, floor lamp, piano,
  bathtub
- 7 foods: pizza slice, burger, ice cream cone, cupcake, donut, ramen bowl, hot dog
- 5 pieces of sports equipment: soccer ball, tennis racket, skateboard, bowling pin, boxing glove
- 11 musical instruments: guitar, drum, trumpet, saxophone, harp, xylophone, maracas, tambourine,
  accordion, handbell, metronome
- 11 computer symbols: floppy disk, monitor, computer mouse, power button, wifi, cursor, folder, game
  controller, padlock, hourglass, magnifier
- 11 large basic shapes: circle, square, triangle, diamond, star, hexagon, heart, plus, arrow, ring,
  chevron
- 11 sci-fi insignia (an original set): winged orb, triple chevron, ringed star, crossed blades,
  banded shield, crown, trident, atom, anchor, cog, laurel
- 10 weather symbols: sun, rain cloud, thunderstorm, snowflake, rainbow, tornado, umbrella,
  thermometer, windsock, snowman
- 10 space objects: ringed planet, crescent moon, comet, spiral galaxy, astronaut helmet, satellite,
  telescope, constellation, asteroid, lunar lander
- 14 flags (generic designs, not national flags, since the theme recolors them): waving flag,
  pennant, swallowtail, checkered flag, pirate flag, hanging banner, signal flag, cross flag, striped
  flag, crossed flags, golf flag, bunting, tattered flag (at half-mast), summit flag
- 16 holiday symbols: decorated tree, jack-o-lantern, gift, easter egg, candy cane, ornament,
  menorah, fireworks, birthday cake, valentine heart, shamrock, paper lantern, dreidel, snow globe,
  wreath, jingle bells
- 16 game icons: bullet, crosshair, fire, water, lightning, ice crystal, leaf, health pack, potion,
  coin, key, bomb, sword, kite shield, bow, treasure chest
- 12 tools: hammer, wrench, screwdriver, saw, scissors, paintbrush, light bulb, pliers, axe, magnet,
  drill, ruler
- 11 game pieces: pawn, rook, knight, bishop, king, die, puzzle piece, playing card, domino, meeple,
  dartboard
- 11 road signs: stop sign, yield sign, traffic light, warning sign, one-way sign, railroad crossing,
  no entry, speed limit, traffic cone, parking sign, curve ahead
- 12 clothing items: t-shirt, sneaker, sunglasses, mitten, sock, dress, necktie, boot, trousers,
  handbag, wristwatch, backpack
- 32 characters: one letter or digit of the badge alphabet, `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`,
  on one of 8 tiles (rounded square, circle, hexagon or shield, plain or inverted). The tiles are
  assigned so look-alike glyphs such as C/G, B/D, S/8 and P/R never share one
- 5 emoji: ghost, headphones, camera, trophy, unicorn, drawn from the monochrome Noto Emoji font
  so they take the theme colors like every other subject

The five subject detail fields mean different things for each kind:

| Field | Android head | Building | Animal | Vehicle | Plant | Furniture | Food | Sports |
|---|---|---|---|---|---|---|---|---|
| Detail A (8) | visor | window pattern | eye style | window pattern | blooms: berries, blossoms, stars, hearts, apples, lemons, sparkles, bells | fabric: stripes, bands, polka dots, checks, diamonds, zigzag, plaid, scales | toppings: sprinkles, seeds, dots, stars, hearts, drizzle, chips, rings | print: the same 8 patterns as fabric |
| Detail B (8) | mouth | door | nose and mouth | trail: smoke, flames, speed lines, sparks, bubbles, vapor, stars, zigzag | pot: terracotta, planter, bowl, vase, crate, mound, jar, teacup | companion: cat, book stack, potted plant, teapot, radio, globe, candle, gift box | serving: round plate, wooden board, napkin, tray, cake stand, picnic cloth, leaf, bento box | gear: whistle, water bottle, trophy, medal, stopwatch, cone, cap, corner flag |
| Detail C (4) | antenna, ear discs, cable, fin | antenna, flag, chimney, satellite dish | collar, bow, bow tie, scarf | antenna, flag, siren, fin | butterfly, bee, bird, ladybug | picture frame, round mirror, window, bunting | cherry, candle, flag pick, mint leaf | motion: speed lines, sparks, stars, dust puffs |
| Symbol (16) | forehead decal | sign plaque | forehead mark | emblem | pot label | plaque | label | team badge |
| Detail D (4) | stripes, dots, circuit, bolts | steps, fence, bushes, lamp posts | whiskers, spots, blush, stripes | stripe, double stripe, checker band, zigzag stripe | grass tufts, pebbles, fallen petals, seedlings | oval rug, floorboards, checker tiles, fringed rug | fork, spoon, chopsticks, cup | pitch: grass, court lines, wood floor, ice |

The fifteen icon kinds (instruments through emoji) share their details: a fill
pattern (the same 8 as fabric), a backdrop (circle, square, diamond, hexagon, shield, starburst, ring
or banner), an effect (music notes, sparkles, rays or orbit dots), a base (underline, brackets,
dotted line or pedestal) and a badge symbol. Their geometry lives in `icons.py` as plain data, which
`docs/build_lab.py` exports to the browser lab.

The owl and the panda never wear the bow tie: where other animals would get one, they get no
accessory. They are the closest look-alikes of the fox and the cat, so this keeps each pair apart.

**Themes** set the background, its pattern, the fonts and the 16 colors that every color feature
indexes into. The badge bits then pick one of 8 hues (red, orange, yellow, green, cyan, blue,
violet or magenta) and a tone: either the theme color fading into the hue, or the hue itself from
light to dark. The gradient runs left to right, top to bottom, diagonally or radially, with a
highlight streak along the same direction (a ring for radial gradients). That gives 64
backgrounds per theme. `tools/tune_gradients.py` picks each theme's streak strength, its 8
gradient colors and its 8 light-to-dark tone pairs as strong as the palette allows: every palette color keeps at least 2:1 contrast
against the background and every gradient color, and 1.8:1 inside the narrow streak band
(checked by the tests). `tools/spread_palettes.py` keeps a theme's 16 colors apart: no two are
closer than 15 in CIEDE2000, so two different color values never look alike on a small badge.

**512-bit checksums** (SHA-512) are drawn as two badges in one frame, numbered 1 and 2. Both
badges depend on the whole checksum. The frame takes its colors from badge 1's theme.

![SHA-512 of "hello"](docs/examples/sha512-pair.svg)

## Document style

The second style is the **Document badge**, made for engineering documents: flat color, no
gradients or glow, one technical typeface, and neutral spelling-alphabet code words in place of
status words. Ask for it with `--style document` or `Badge.from_file(path, style="document")`.

| | | | |
|---|---|---|---|
| ![drawing](docs/examples/doc-drawing.svg)<br>Drawing sheet · `drawing-rev-9.pdf` | ![blueprint](docs/examples/doc-blueprint.svg)<br>Blueprint · `drawing-rev-31.pdf` | ![whiteprint](docs/examples/doc-whiteprint.svg)<br>Whiteprint · `drawing-rev-10.pdf` | ![graph](docs/examples/doc-graph.svg)<br>Graph paper · `drawing-rev-12.pdf` |
| ![manila](docs/examples/doc-manila.svg)<br>Manila · `drawing-rev-8.pdf` | ![slate](docs/examples/doc-slate.svg)<br>Slate · `drawing-rev-44.pdf` | ![hivis](docs/examples/doc-hivis.svg)<br>Hi-vis · `drawing-rev-16.pdf` | ![redline](docs/examples/doc-redline.svg)<br>Redline · `drawing-rev-19.pdf` |
| ![forest](docs/examples/doc-forest.svg)<br>Forest · `drawing-rev-26.pdf` | ![plum](docs/examples/doc-plum.svg)<br>Plum · `drawing-rev-4.pdf` | ![orange](docs/examples/doc-orange.svg)<br>Safety orange · `drawing-rev-15.pdf` | ![sky](docs/examples/doc-sky.svg)<br>Sky · `drawing-rev-3.pdf` |
| ![rose](docs/examples/doc-rose.svg)<br>Rose · `drawing-rev-6.pdf` | ![mint](docs/examples/doc-mint.svg)<br>Mint · `drawing-rev-2.pdf` | ![teal](docs/examples/doc-teal.svg)<br>Teal · `drawing-rev-5.pdf` | ![lilac](docs/examples/doc-lilac.svg)<br>Lilac · `drawing-rev-1.pdf` |

What you see at a glance, largest first:

- **Sheet** (16), each with its own paper color: Drawing sheet, Blueprint, Whiteprint, Graph paper, Manila, Slate, Hi-vis, Redline, Forest, Plum, Safety orange, Sky, Rose, Mint, Teal, Lilac.
- **Subject** (128): one large flat silhouette, on the left or the right half, filled with 1 of 8
  key colors. The first 17 are engineering symbols.
- **Background motif** (8, in a pale tint of 1 of 8 colors): panel, diagonal band, disc, corner block, vertical band, horizontal band, rings, hatched panel.
- **Outline** (8): square, rounded, top-right and bottom-left cut, top-left and bottom-right cut, all four cut, side notches, rounded outer end, top and bottom notches. The frame line has 1 of 8 colors and 1 of 4
  styles (thin, thick, dashed, dash-dot).
- **Handle and monogram**: two BIP-39 words, and two large characters in a box with 1 of 4 shapes
  (square, rounded, octagon, oval) and 1 of 8 colors.
- **Spine**: 12 color bands between the subject and the text, like the bands on a resistor.
- **Glyphs** (6): one row of large glyphs. Each is 1 of 16 shapes
  (circle, square, triangle, diamond, star, plus, saltire, heart, crescent, sun, drop, bolt, hourglass, ring, arrow, clover) with 1 of 4 fills (solid, outline, half, striped) on 1 of 4 backings
  (square tile, round tile, square frame, ring), in two colors. On a tile the glyph is paper-colored, the tile takes
  the backing color and its edge takes the glyph color.

Below the handle are the first and last 8 hex digits of the checksum itself, so the badge can be
checked against a written checksum, and the code word on a colored chip. Under that are 10 more
characters on two colored chips and a small mark glyph. The hex digits are the only part that is
not drawn from the badge bits.

The badge is a fingerprint, not a way to carry the checksum. Its bits are
`document.doc_mix(checksum)`: SHA-256 of `"visual256/document/0.1"`, the part index and the whole
checksum, which cannot be turned back. A file's Document badge and its Netrunner ID are unrelated.
All 256 badge bits are drawn, most significant bit first, and
`document.doc_encode(document.doc_decode(bits)) == bits`:

| Bits | Width | Feature | Controls |
|---|---|---|---|
| 0–3 | 4 | Theme | 16 sheets: paper, ink and the 8-color palette |
| 4–6 | 3 | Key color | fills the subject |
| 7–9 | 3 | Outline | 8 badge outlines |
| 10–12 | 3 | Background motif | 8 large shapes behind the subject |
| 13–15 | 3 | Motif color | the motif is a pale tint of this color |
| 16–16 | 1 | Subject side | subject on the left or on the right |
| 17–23 | 7 | Subject | 128 subjects in 11 kinds (listed below) |
| 24–26 | 3 | Frame color | the badge outline |
| 27–28 | 2 | Frame style | thin, thick, dashed or dash-dot |
| 29–32 | 4 | Code word | one of 16 spelling-alphabet words |
| 33–35 | 3 | Code chip color | chip behind the code word |
| 36–37 | 2 | Monogram box | square, rounded, octagon or oval |
| 38–40 | 3 | Monogram color | fills the monogram box |
| 41–51 | 11 | Handle word 1 | BIP-39 word, 1 of 2048 |
| 52–62 | 11 | Handle word 2 | BIP-39 word, 1 of 2048 |
| 63–122 | 60 | Characters | 12 characters, 5 bits each: the 2-character monogram, then two groups of 5 |
| 123–128 | 6 | Character chips | chip color of each character group, 3 bits each |
| 129–135 | 7 | Mark | small glyph beside the characters: 1 of 8 colors (3 bits), then 1 of 16 shapes (4 bits) |
| 136–171 | 36 | Spine | 12 color bands between subject and text, 3 bits each |
| 172–255 | 84 | Glyphs | 6 large glyphs, 14 bits each: backing (2), backing color (3), fill (2), glyph color (3), shape (4) |

Subjects, in order: **engineering** (17): gear, gear pair, gate valve, globe valve, hex bolt, hex nut, resistor, capacitor, coil spring, I-beam, pressure gauge, ball bearing, piston, pump, diode, battery, LED; **tool** (12): hammer, wrench, screwdriver, saw, scissors, paintbrush, light bulb, pliers, axe, magnet, drill, ruler; **shape** (11): circle, square, triangle, diamond, star, hexagon, heart, plus, arrow, ring, chevron; **sign** (11): stop sign, yield sign, traffic light, warning sign, one-way sign, railroad crossing, no entry, speed limit, traffic cone, parking sign, curve ahead; **instrument** (11): guitar, drum, trumpet, saxophone, harp, xylophone, maracas, tambourine, accordion, handbell, metronome; **computer** (11): floppy disk, monitor, computer mouse, power button, wifi, cursor, folder, game controller, padlock, hourglass, magnifier; **insignia** (10): winged orb, triple chevron, ringed star, crossed blades, banded shield, crown, trident, atom, anchor, laurel; **piece** (11): pawn, rook, knight, bishop, king, die, puzzle piece, playing card, domino, meeple, dartboard; **space** (10): ringed planet, crescent moon, comet, spiral galaxy, astronaut helmet, satellite, telescope, constellation, asteroid, lunar lander; **weather** (10): sun, rain cloud, thunderstorm, snowflake, rainbow, tornado, umbrella, thermometer, windsock, snowman; **flag** (14): waving flag, pennant, swallowtail, checkered flag, pirate flag, hanging banner, signal flag, cross flag, striped flag, crossed flags, golf flag, bunting, tattered flag, summit flag.

Within a sheet no two palette colors are closer than 15 in CIEDE2000, and every color has at
least 2:1 contrast against the sheet. No two sheets have paper colors closer than 11.

SHA-512 checksums are drawn as two Document badges on one plain sheet, numbered 1 and 2:

![SHA-512 of "hello", Document style](docs/examples/doc-sha512-pair.svg)

## Spoken backup

`badge.mnemonic()` and `--format words` give the standard BIP-39 encoding of the checksum itself,
per 256-bit part:
24 words, where the last word also carries an 8-bit checksum. It is useful for reading a checksum
over the phone. `visual256.bip39.from_mnemonic(words)` turns the words back into bytes and checks
the checksum; the first four letters of each word are enough.

## Browser preview

[`docs/netrunner-lab.html`](docs/netrunner-lab.html) is a self-contained page that draws the same
badges in the browser, with every layout, display and theme side by side, a one-bit-flip test and
a readout of every feature, plus a section that draws the Document badge of the same input with
its readout, sheets, outlines, motifs, glyph backings and glyph fills. It is built from `docs/lab-template.html` by `python docs/build_lab.py`,
which injects the theme collection and word list from the package. Its drawing code mirrors
`src/visual256/draw.py` and `src/visual256/document.py`; change both together.

## Development

```bash
pip install -e ".[dev]"
```

```bash
pytest
```

The tests check that every badge value survives `encode(decode(x))`, that flipping any single
checksum bit changes more than a quarter of the bits of every badge, the official BIP-39 test
vectors, palette contrast in every theme, and that every theme × layout × display combination and
every value of each face feature draws valid SVG. For the Document style they also check that
flipping any single badge bit changes the drawing.

## License

MIT, see [LICENSE](LICENSE). Bundled third-party material keeps its own license:

## Third-party material

- `src/visual256/data/bip39_english.txt`: the BIP-39 English word list from
  [bitcoin/bips](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt), MIT license.
  Its SHA-256 is checked at load time.
- `src/visual256/fonts/`: subsets of Chakra Petch, JetBrains Mono, Spectral, Audiowide,
  Silkscreen, Saira Stencil One and Noto Emoji (only the 5 emoji subjects), under the SIL Open
  Font License 1.1 (license texts alongside). Text in every output is drawn as outlines, so no fonts need to be installed.
- `tests/data/bip39_vectors_256.json`: the 256-bit English entries from
  [trezor/python-mnemonic](https://github.com/trezor/python-mnemonic/blob/master/vectors.json),
  MIT license.
