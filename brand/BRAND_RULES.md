# BubbleComet brand rules

These rules are what the engine checks every image and every line of copy against. Each one is written so a stranger, or a model, could check it: concrete, measurable, with an example.

BubbleComet is my independent print-on-demand shop on [Redbubble](https://www.redbubble.com/people/BubbleComet/shop). It sells hand-drawn sticker characters (a sitting frog in eight colours and several expressions, a pond frog, and pink sharks) and original paintings as wall art. Redbubble prints and ships every order.

## Rule zero: the characters are hand drawn

Every BubbleComet character is drawn by hand in Procreate, and every listing says so: *"Hand drawn in Procreate by an independent LGBTQ+ artist."* The engine must never make that sentence untrue.

- **AI never draws, redraws or edits a character.** The character art goes into every image untouched, from my own exported PNG or SVG.
- **AI makes what goes around the character:** scenes, backgrounds, props, lighting, product-in-context shots, layout options and copy drafts.
- **The self-check fails any image** where a character's outline, colours or face differ from the source file.

This is also the most useful thing the engine proves. Brands that sell handmade work can't use raw AI output, but they still need a lot of campaign images.

## Palette

### Character colours

The sitting frog comes in eight body colours, each with its own cheek colour. Hex values are the dominant body colour measured from the print files (`docs/redbubble/SINGLES_BACKGROUNDS.csv` in the shop repo). Each pastel is that colour mixed 75% toward white, and it's the background behind that character on the shop.

| Frog | Body | Cheeks | Pastel background |
|---|---|---|---|
| Blue | `#8DDEE2` | green | `#E2F7F8` |
| Green | `#A5CD50` | yellow | `#E8F2D3` |
| Orange | `#E59C54` | red | `#F8E6D4` |
| Pink | `#FEA4D7` | purple | `#FFE8F5` |
| Purple | `#A97CEB` | light blue | `#EADEFA` |
| Red | `#CD5155` | magenta | `#F2D4D4` |
| Teal | `#51CDA8` | olive green | `#D4F2E9` |
| Yellow | `#FFD148` | orange | `#FFF4D1` |
| Basic and pond frog | `#8DBB2B` | pink | `#E2EECA` |
| Pink shark | `#FDA3D6` | — | `#FFE8F5` |

- **Outline:** solid black on every character.
- **Shop mark:** the bubble logo is `#7EB8FF`.

### Rules

1. A campaign image uses **the featured character's pastel as its main background** (most of the frame), its body colour as an accent, and black for outlines and type. Measure it: at least half the frame should be within the pastel family.
2. **The "Blushing" frogs and the basic frogs sit on pure white** `#FFFFFF`, never a pastel. That's the shop's rule and the engine keeps it.
3. **At most two character colours in one image**, unless the image is a deliberate rainbow line-up of the whole set (like the eight-colour frog sheet).
4. **No dark or moody backgrounds behind the characters.** The shop is pastel and bright. Dark surfaces belong to my portfolio site, not the shop.

## Type

- **Wordmark:** `Bubblecomet.png`, "BubbleComet" in black on a blue cloud outline. It's artwork, so never retype it in a font, recolour it or stretch it. Where it would be too small to read, use the bubble mark (`bubbleLogo-blue-notxt.svg`) instead.
- **Text on campaign images:** borrowed from my Avery Ember Day brand. Use **Outfit** (600) for headlines, **Inter** (400) for small text, and **Sriracha** only for a short playful word or two. All three are free on Google Fonts. *(Proposed for the shop. The shop has no type system of its own yet.)*
- **At most 6 words of text on an image.** The art is the message.
- Text is black or the featured character's body colour, never white on a pastel (it fails contrast).

## Illustration style

Measured from the live designs, so generated scenes can match the characters instead of fighting them.

- **Line:** thick, even, solid black outline around every shape, with rounded ends. Inner details (mouth, fins, toes) use the same black line, slightly thinner.
- **Fill:** flat colour. At most one lighter tone for a belly or highlight (the shark's belly). No gradients, no texture, no rendered shading.
- **Shapes:** round and chunky. The frog is a soft pear shape with two bump eyes on top.
- **Faces:** small solid black dot eyes, a tiny line mouth (a "v" smile, a frown or a squiggle), and oval blush cheeks. The faces stay simple. Expression comes from the mouth and the eye shape (open, sleepy, snoozy).
- **Scenes the engine generates must match:** flat colour, a bold outline or none at all, simple shapes, and no photoreal rendering next to the characters. Soft, simple product-in-context photos are fine when the character is shown as a printed sticker on a real object.

## Voice

The listing voice is already set on the live shop.

- **Title:** the character's name, colour and expression, with the default face dropped. A Hi Happy frog is "Teal Frog". A sad one is "Sad Teal Frog".
- **Description:** always exactly two sentences.
  1. A short, playful line about the design that changes per listing, like "A chompy pink shark who slays." or "A teal frog sitting pretty with dot eyes, a tiny smile, and blush cheeks."
  2. Always exactly: **"Hand drawn in Procreate by an independent LGBTQ+ artist."**
- **Tags:** words a shopper actually types: the animal, colour, pose, mood and product ("pink shark", "kawaii frog", "frog gift"). A tag must match the art: a teal frog is never tagged "blue frog". Never use the artist or shop name as a tag. Up to 15 on Redbubble.
- **Sounds like:** cute, a little silly, warm, confident. Short sentences.
- **Never sounds like:** salesy ("buy now!", "limited time"), corporate, or ironic about the characters.
- **Never claims:** that I ship, pack or fulfil orders (Redbubble does), waterproofing or durability, sales numbers, or "AI-made" art.

## Do / don't

Each rule has an example in [`references/`](references/).

1. **Do** keep each character exactly as drawn: same outline, same colours, same face. *Example:* `01-hi-happy-frog-eight-colours.png`, where all eight frogs are one drawing with new colours.
2. **Do** put a character on its own pastel, or white for the Blushing and basic frogs. *Example:* the Teal Frog listing on `#D4F2E9`.
3. **Do** keep scenes flat and simple so the character stays the focus. *Example:* `03-chompy-shark-raster-vs-svg.png`, where 5 flat colours carry the whole design.
4. **Don't** let a scene use rendered 3D, photoreal lighting or texture behind a flat character. *Example:* a generated image of a frog on a glossy 3D lily pad fails.
5. **Don't** add a second character colour that clashes with the first, or more than two in one image. *Example:* a red frog and a pink shark sharing a frame fails rule 3 of the palette.

## Reference images

Copied into `references/` are my own shop samples, which are already public. The mood boards stay off GitHub because they may contain other people's images.

| File | Why it fits |
|---|---|
| `01-hi-happy-frog-eight-colours.png` | The whole colour system: one drawing, eight body colours, each with its own cheek colour |
| `03-chompy-shark-raster-vs-svg.png` | Line weight, flat fills and the single lighter belly tone |

**To add (from the shop repo, `content/stickers/_library/`):** one of each expression (Hi, Sleepy, Snoozy × Happy, Sad, Silly), the pond frog, each shark pose, and one painting, to get to 15–20 images. Local mood boards to look at but not upload: *Pastel End* and *Space Sweet* in my brand folder.
