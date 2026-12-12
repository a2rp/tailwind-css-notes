# Chapter 013: Colors, Opacity, and Color Schemes

Color utilities can set text, backgrounds, borders, outlines, rings, fills, and strokes. Tailwind's default palette offers named color families and numbered shades. The exact available values can be customized through theme variables, so use your project's theme as the source of truth.

## Read color utilities

```html
<section class="border border-slate-200 bg-white p-5 text-slate-900">
  <h2 class="text-indigo-700">Colorful heading</h2>
  <p class="text-slate-600">Muted supporting copy.</p>
</section>
```

`bg-white` sets a background, `text-slate-900` sets foreground text, and `border-slate-200` sets a subtle border. For consistent design, choose a small palette with roles for primary actions, surfaces, foregrounds, muted content, and status messages.

The `text-` prefix can refer to either a text size or a text color, for example `text-xl` and `text-indigo-700`. Read the suffix and check the docs if the intended utility is unclear.

## Use opacity modifiers

A slash modifier can apply opacity to a supported color utility:

```html
<div class="bg-slate-950/70 text-white">A translucent dark surface</div>
```

Opacity is useful for overlays, muted borders, and layered backgrounds. It can also reduce contrast. Check the final composited result against the background instead of judging the color in isolation.

For example, this overlay may make small text difficult to read:

```html
<div class="bg-black/30 text-slate-500">Check this contrast</div>
```

If the text is part of the interface, choose a stronger foreground and test it with a contrast checker.

## State colors and meaning

Use visual color as one cue, not the only cue. An error should have text or an icon in addition to a red border; a successful action should have a label or status text in addition to a green background.

```html
<p class="rounded-md border border-rose-300 bg-rose-50 p-3 text-rose-950" role="alert">
  Your email address needs to be corrected.
</p>
```

The `role="alert"` is appropriate only when the message should be announced immediately. For a static page description, choose semantic markup and ARIA behavior that matches the interaction rather than adding roles by habit.

## Coordinate with native controls

Browsers draw controls such as checkboxes, form inputs, and scrollbars. A color-scheme utility can signal whether the page uses a light or dark native control palette. Use it alongside deliberate foreground and background colors; it does not automatically theme every custom element.

```html
<html class="scheme-light">
  <!-- page content -->
</html>
```

If the document supports both themes, coordinate the color-scheme behavior with the same theme state used by the rest of the interface.

## Define a custom color

In v4, add a color token in the `@theme` block:

```css
@import "tailwindcss";

@theme {
  --color-brand-600: oklch(0.48 0.16 260);
  --color-brand-700: oklch(0.41 0.16 260);
}
```

Then use it:

```html
<button class="bg-brand-600 text-white hover:bg-brand-700">Continue</button>
```

Test color combinations for readability and ensure both default and hover states meet the product's contrast goals. Do not choose brand colors solely because their names look suitable.

## Exercises and answers

### Exercise 1
Which classes set the background and the text color here: `bg-amber-100 text-amber-950`?

**Answer:** `bg-amber-100` sets the background; `text-amber-950` sets the text color.

### Exercise 2
What can `bg-black/50` communicate?

**Answer:** A black background color with a 50% opacity modifier, subject to the utility's supported color syntax and final composition with what is behind it.

### Exercise 3
Why is a red border alone a weak way to communicate a form error?

**Answer:** Some users may not perceive the color difference, and the error's meaning is not explicit. Include a clear text message and appropriate programmatic association.

### Exercise 4
What should you test after changing a color token?

**Answer:** Contrast and readability across backgrounds, text, borders, hover/focus states, and both light/dark themes where supported.

## Challenge: build a readable status palette

Create success and warning messages with background, border, and text colors. Each message must state its meaning in words.

**One possible solution:**

```html
<div class="rounded-lg border border-emerald-300 bg-emerald-50 p-4 text-emerald-950">
  <strong>Success:</strong> Your profile was saved.
</div>
<div class="mt-3 rounded-lg border border-amber-300 bg-amber-50 p-4 text-amber-950">
  <strong>Warning:</strong> Your session expires soon.
</div>
```

Check these combinations in the actual browser and with a contrast checker. The status word makes the meaning available without relying on color alone.

## Key takeaways

- Color utilities style text, surfaces, borders, and other visual parts.
- Opacity changes the composited result and may weaken contrast.
- Use color plus clear text or another cue for status and errors.
- Theme tokens help maintain a coherent palette.
- Re-test contrast after color or background changes.

## References

- [Colors](https://tailwindcss.com/docs/colors)
- [Background color](https://tailwindcss.com/docs/background-color)
- [Text color](https://tailwindcss.com/docs/color)
- [Theme variables](https://tailwindcss.com/docs/theme)
- [MDN: color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/color-scheme)