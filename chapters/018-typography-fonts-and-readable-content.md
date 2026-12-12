# Chapter 018: Typography, Fonts, and Readable Content

Typography affects readability, hierarchy, and the personality of a page. Tailwind utilities control font family, size, weight, line height, letter spacing, alignment, decoration, wrapping, and more.

## Build a clear type hierarchy

```html
<article class="max-w-prose">
  <p class="text-sm font-semibold uppercase tracking-wide text-indigo-700">Field guide</p>
  <h1 class="mt-2 text-3xl font-bold tracking-tight text-slate-950">Designing for clarity</h1>
  <p class="mt-4 text-lg leading-8 text-slate-700">Good type choices help people find the important idea and read the details comfortably.</p>
</article>
```

The small label, large heading, and readable paragraph create a hierarchy. The `leading-8` utility adds line height, while `max-w-prose` keeps the line length controlled. A heading should communicate document structure with a real heading element, not just large text.

## Font families and weights

Utilities such as `font-sans`, `font-serif`, and `font-mono` choose a font stack. A theme can define a custom family using a variable such as `--font-display`. Font-weight utilities such as `font-medium`, `font-semibold`, and `font-bold` set emphasis.

A font needs to be available to the browser, either as a system font or through a properly loaded web font. A font-family class does not download a font file. If a custom font fails to load, define sensible fallback fonts and test the page with network loading disabled.

## Size, line height, and line length

A font-size utility sets the text size and may include a default line height. You can control line height separately with `leading-*` utilities. Larger headings usually need a tighter line height, while body text often benefits from more vertical space.

```html
<p class="max-w-prose text-base leading-7 text-slate-700">
  Keep paragraphs at a comfortable width so readers do not have to track a very long line from one side of the display to the other.
</p>
```

The `max-w-prose` measure is one helpful starting point, not a universal rule. Test with the actual font, language, screen size, and user zoom.

## Alignment and decoration

`text-left`, `text-center`, and `text-right` control alignment. Long-form text is usually easier to read when aligned to the start. Underlines and other decorations communicate meaning, especially for links. Do not remove link decoration unless there is another clear visual distinction.

```html
<a class="font-medium text-blue-700 underline decoration-2 underline-offset-4" href="/docs">
  Read the documentation
</a>
```

## Wrapping, truncation, and long words

Utilities for whitespace, word breaking, overflow, and line clamping can manage long content. Truncation should not silently hide important information. If a title is shortened visually, keep the full accessible text and provide a way to read the complete value when needed.

```html
<p class="break-words">A very long URL or identifier can wrap instead of forcing a page-wide overflow.</p>
```

Choose the behavior based on the content type. Code snippets may need horizontal scrolling, whereas prose should generally wrap.

## Responsive typography

A responsive heading can use a base size and grow at larger viewports:

```html
<h1 class="text-3xl font-bold sm:text-4xl lg:text-5xl">A responsive heading</h1>
```

Use a reasonable scale rather than increasing every text element at every breakpoint. Test with browser zoom and real translations; long labels often reveal a layout problem before font size does.

## Exercises and answers

### Exercise 1
Which utility controls font weight in `font-semibold`?

**Answer:** It sets a semibold font weight.

### Exercise 2
Why is `max-w-prose` useful on a long paragraph?

**Answer:** It limits line length to a comfortable measure, though the right width depends on font, language, and layout.

### Exercise 3
Does `font-display` automatically download a font?

**Answer:** No. It selects a font family defined in the theme, but the font itself must be available or loaded separately.

### Exercise 4
Why might removing link underlines reduce usability?

**Answer:** Readers may have difficulty distinguishing a link from surrounding text, especially when color is the only cue.

## Challenge: style an article introduction

Create a category label, a responsive heading, and a body introduction with readable line height and width. Keep the label visually distinct from the main heading.

**One possible solution:**

```html
<header class="max-w-prose">
  <p class="text-sm font-semibold uppercase tracking-wide text-indigo-700">Beginner guide</p>
  <h1 class="mt-2 text-3xl font-bold tracking-tight text-slate-950 sm:text-4xl">Build your first utility-styled page</h1>
  <p class="mt-4 text-lg leading-8 text-slate-700">Learn how small classes can shape a clear layout without hiding the HTML structure.</p>
</header>
```

Check the heading at mobile width and 200% zoom. If it wraps awkwardly, adjust the text or scale before adding a fixed width.

## Key takeaways

- Use semantic heading elements to express hierarchy.
- Readability depends on size, line height, line length, contrast, and font loading.
- Keep link affordances clear and do not hide essential content with truncation.
- Responsive type should remain legible at narrow widths and increased zoom.
- Custom font utilities select a family; the font must still be loaded or installed.

## References

- [Font family](https://tailwindcss.com/docs/font-family)
- [Font size](https://tailwindcss.com/docs/font-size)
- [Line height](https://tailwindcss.com/docs/line-height)
- [Text alignment](https://tailwindcss.com/docs/text-align)
- [Text wrap](https://tailwindcss.com/docs/text-wrap)