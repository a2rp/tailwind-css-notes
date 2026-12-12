# Chapter 019: Backgrounds, Borders, Outlines, and Shadows

Background, border, outline, and shadow utilities help separate sections and show component boundaries. Use them to support hierarchy rather than decorate every element with a different effect.

## Background color and images

`bg-*` utilities set background colors. A background image can be sized and positioned with utilities such as `bg-cover` and `bg-center`:

```html
<div class="min-h-56 rounded-xl bg-[url('/images/mountain.jpg')] bg-cover bg-center p-6 text-white">
  <h2 class="text-2xl font-bold">Explore the trail</h2>
</div>
```

A CSS background image is decorative and has no `alt` attribute. If the image conveys essential information, use an `<img>` with appropriate alternative text instead. Add an overlay or color treatment only if it keeps text readable over the image.

## Borders and radius

Border width, color, style, and radius can be styled separately:

```html
<article class="rounded-xl border border-slate-200 bg-white p-5">
  <h2 class="font-semibold">Saved search</h2>
</article>
```

A subtle border can define a card without a strong shadow. `rounded-*` utilities change the corners. Use a small, consistent set of radius sizes across similar controls and surfaces.

## Outlines and rings for focus

An outline is drawn outside an element and does not take up layout space. Rings are useful for layered emphasis. Preserve a visible keyboard focus indicator:

```html
<button class="rounded-md border px-4 py-2 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-700">
  Open settings
</button>
```

Do not replace focus styling with a subtle shadow that disappears against some backgrounds. Test keyboard navigation and verify the focus indicator on both light and dark surfaces.

## Shadows and depth

Utilities such as `shadow-sm`, `shadow-md`, and `shadow-lg` add depth. Prefer a few meaningful levels: a page surface, a raised menu, and perhaps a modal. Too many shadows create visual noise and can reduce the apparent clarity of borders.

```html
<div class="rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
  <p class="font-medium">Account summary</p>
</div>
```

A shadow is not a substitute for a border or a clear grouping when users need to understand the structure. In forced-colors or high-contrast modes, shadows may not communicate boundaries reliably.

## Background gradients and color blending

Tailwind includes gradient and blending utilities, but gradient utility names can change between major versions. Use the current v4 docs for the exact syntax. A restrained gradient can help a hero surface, while plain solid colors are often better for controls and long reading areas. Always test text contrast against the final background, especially when the gradient changes across the text area.

## Layered surfaces

A consistent surface system can define page background, card background, border, and focus treatment. This can be encoded in theme tokens so that the same component works in both light and dark modes. Avoid using a different arbitrary border and shadow on every card; reuse a design pattern.

## Exercises and answers

### Exercise 1
What is one difference between an outline and a border?

**Answer:** A border is part of the element's box edge. An outline is drawn outside the border and does not occupy layout space.

### Exercise 2
Why is a CSS background image not always a good way to display important content?

**Answer:** Background images do not have an `alt` attribute. If the image carries meaning, use an image element with appropriate alternative text.

### Exercise 3
Should shadows be used as the only focus indicator?

**Answer:** No. Use a clear visible keyboard focus style such as an outline or an equally obvious treatment, and test its contrast across surfaces.

### Exercise 4
What should you verify before placing white text on a gradient?

**Answer:** Verify contrast across every part of the gradient where the text appears, including at narrow sizes or when the gradient scales differently.

## Challenge: create a layered callout

Build a light callout with a border, rounded corners, subtle shadow, and a focus-visible link. Keep the foreground and background contrast clear.

**One possible solution:**

```html
<aside class="rounded-xl border border-indigo-200 bg-indigo-50 p-5 shadow-sm">
  <h2 class="font-bold text-indigo-950">New in this release</h2>
  <p class="mt-2 text-indigo-900">You can now save a custom search.</p>
  <a class="mt-3 inline-block font-medium text-indigo-800 underline focus-visible:outline-2 focus-visible:outline-offset-2" href="/release-notes">
    Read release notes
  </a>
</aside>
```

Tab to the link and inspect the outline. If the page uses a dark theme, define a matching dark surface and verify that the same focus treatment remains visible.

## Key takeaways

- Backgrounds, borders, and shadows should reinforce structure and hierarchy.
- Use image elements with alternative text for meaningful images.
- Keep keyboard focus indicators visible and test them across surfaces.
- Check text contrast over images and gradients.
- Prefer a consistent surface system over one-off decoration.

## References

- [Background color](https://tailwindcss.com/docs/background-color)
- [Background image](https://tailwindcss.com/docs/background-image)
- [Border radius](https://tailwindcss.com/docs/border-radius)
- [Outline style](https://tailwindcss.com/docs/outline-style)
- [Box shadow](https://tailwindcss.com/docs/box-shadow)