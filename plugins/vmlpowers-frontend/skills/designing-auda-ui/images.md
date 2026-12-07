# Images

Only two treatments are allowed. Anything else (full colour, duotone with two hues, filters that raise saturation) is off-brand.

## 1. Greyscale

0% saturation, done at build time. Use runtime `filter: grayscale(1)` only for deliberate hover effects.

```js
import sharp from 'sharp';
await sharp('in.jpg').grayscale().toFile('out.jpg');
```

## 2. Single-hue overlay

Greyscale image plus one overlay colour from one ramp at reduced opacity.

```html
<div class="tint"><img src="out.jpg" alt=""></div>
```

```css
.tint { position: relative; }
.tint::after {
  content: "";
  position: absolute;
  inset: 0;
  background: var(--blue-4);
  opacity: 0.55;
  mix-blend-mode: multiply; /* screen for light hues */
  pointer-events: none;
}
```

| Setting | Default (*derived*) |
|---|---|
| Overlay colour | One ramp, steps 3-5 |
| Opacity | 40-70% |
| Blend mode | `multiply` for dark hues, `screen` for light hues |
| Hues per image | One |

Tune within these bounds. The overlay is that section's colour field: no other hue in the same section (see `colour-and-contrast.md`, one colour field at a time).

## Tone clamping

Keep image tones inside the palette. Clamp the black point and contrast so a photo never out-shouts type. Pure black and pure white areas are out of range: aim for roughly `grey-1` to `grey-8` (*derived*).

## Text over images

Text over an image is content on a ground (tier 1 in `colour-and-contrast.md`).
- Put a scrim or a solid panel between image and text. Never set text on a bare photo.
- The scrim or panel is ink, grey or white, never a second hue.
- Check against the darkest part (for light text) or lightest part (for dark text) of the image behind the letters. Sample that pixel and pass it as hex.
- The hex has no ramp step, so the half rule is "not checked". Place the sampled hex in a half yourself: grey-5 `#818180` or lighter counts as the light half, grey-4 `#686867` or darker as the dark half (between the two, use the nearer step). Then pick a token in the opposite half and check it against the sampled hex.

```bash
node contrast-check.mjs surface "#4F4F4E" --size body-24   # sampled hex behind the text
```

Needs 4.5:1 for small text, 3:1 for large (24px or more rendered).

## Texture tiles

Texture tiles (grain, dot-network) are raster images, not CSS, per the manual.

## Sources

| Source | URL |
|---|---|
| MDN `grayscale()` | https://developer.mozilla.org/en-US/docs/Web/CSS/filter-function/grayscale |
| sharp colour API | https://sharp.pixelplumbing.com/api-colour |
| web.dev blend modes | https://web.dev/learn/css/blend-modes |
