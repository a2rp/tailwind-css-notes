# Chapter 017: Spacing, Sizing, and Container Layouts

Spacing and sizing utilities control how much room elements use and how much space sits between them. A consistent spacing scale makes interfaces feel intentional and easier to revise.

## Padding and margin

Padding is space inside an element's border. Margin creates space outside it. Directional utilities include `p-*`, `px-*`, `py-*`, `pt-*`, `m-*`, `mx-*`, and `mt-*`.

```html
<article class="rounded-xl border p-6">
  <h2 class="text-xl font-bold">Study plan</h2>
  <p class="mt-3">A little space separates the heading from the text.</p>
</article>
```

Here `p-6` creates internal space around all sides and `mt-3` separates the paragraph from the heading. For sibling collections, `gap-*` often communicates the relationship more clearly than adding margin to each child.

## Use the spacing scale consistently

Tailwind maps spacing utilities to a theme scale. Exact mapping can be customized; treat the class names as design tokens, not arbitrary pixel labels. Reuse a few values for card padding, section gaps, and control spacing. Too many unrelated values make a design difficult to tune.

Negative margins such as `-mt-2` can overlap or pull elements together, but should be used deliberately. If the layout requires many negative adjustments, revisit the parent layout, grid tracks, or element sizing.

## Set width and height

Common sizing utilities include:

- `w-full` for full available width.
- `w-auto` for automatic width.
- `max-w-*` for a maximum width.
- `min-h-*` for a minimum height.
- `size-*` for equal width and height where supported.

```html
<main class="mx-auto w-full max-w-4xl px-4 py-10">
  <h1 class="text-3xl font-bold">Article title</h1>
  <p class="mt-4 max-w-prose text-slate-700">Readable copy stays within a comfortable line length.</p>
</main>
```

`mx-auto` centers a block with a constrained maximum width when there is extra horizontal space. `w-full` allows it to fill smaller screens. Side padding prevents content from touching the viewport edges.

## Fixed and fluid dimensions

Use theme-based sizes for common cases. Arbitrary values such as `max-w-[42rem]` are available for unique constraints, but repeated custom dimensions are candidates for a shared token. In responsive interfaces, `min-w-0`, `min-h-0`, and maximum sizes can prevent content from forcing a parent to overflow.

A sizing pattern for a thumbnail might look like:

```html
<img class="size-24 rounded-lg object-cover" src="cover.jpg" alt="Book cover">
```

`size-24` sets equal width and height. `object-cover` keeps the image ratio while filling the box, cropping when necessary.

## The `container` utility

The `container` utility provides a responsive max-width behavior based on configured breakpoints. It is not automatically centered or padded in every setup. A common pattern explicitly adds `mx-auto` and horizontal padding:

```html
<div class="container mx-auto px-4">
  <p>Content stays within a responsive width.</p>
</div>
```

Check the documentation and project theme for how the container is configured. For a particular content region, a `max-w-*` utility may be more predictable.

## Debug box sizing and overflow

If an element is wider than expected, inspect its computed width, padding, border, min-width, and flex/grid parent. Tailwind Preflight applies a consistent border-box model by default, but custom CSS or embedded third-party widgets can affect the result. Long text, unbreakable URLs, and intrinsic image dimensions often cause overflow.

## Exercises and answers

### Exercise 1
Which utility adds internal space on all sides?

**Answer:** `p-*`, for example `p-6`.

### Exercise 2
What is the role of `max-w-4xl mx-auto` on a main content wrapper?

**Answer:** It constrains the maximum width and centers the block when there is extra horizontal space.

### Exercise 3
When is `gap-*` a clearer choice than adding margin to each child?

**Answer:** When the spacing belongs to a relationship among siblings in a flex or grid container.

### Exercise 4
A flex child pushes a layout wider than the screen. Which utility may help it shrink below its intrinsic minimum?

**Answer:** `min-w-0`, alongside inspecting the parent's width and any unbreakable content.

## Challenge: readable article column

Build a page wrapper that fills a narrow viewport without edge-to-edge text, is centered on large screens, and keeps the article copy comfortable to read.

**One possible solution:**

```html
<main class="mx-auto w-full max-w-5xl px-4 py-8 sm:px-6 lg:px-8">
  <article class="max-w-prose">
    <h1 class="text-3xl font-bold">A beginner's guide</h1>
    <p class="mt-4 text-slate-700">A comfortable text width makes long paragraphs easier to read.</p>
  </article>
</main>
```

Check at a small mobile width and on a wide desktop. The outer container controls page alignment; the inner maximum width limits line length.

## Key takeaways

- Padding is internal; margin is external; gaps belong to sibling layout.
- Reuse the spacing scale rather than inventing many one-off values.
- Combine full width with a maximum width for responsive content wrappers.
- `container` behavior depends on configuration; add centering and padding explicitly when needed.
- Inspect min-size, intrinsic content, and box sizing when overflow appears.

## References

- [Padding](https://tailwindcss.com/docs/padding)
- [Margin](https://tailwindcss.com/docs/margin)
- [Width](https://tailwindcss.com/docs/width)
- [Max-width](https://tailwindcss.com/docs/max-width)
- [Container](https://tailwindcss.com/docs/container)