# Chapter 014: Layout, Display, Position, and Overflow

Layout utilities control how elements participate in the page, where positioned elements sit, and what happens when content exceeds a box. Understanding the CSS concepts behind the class names makes layout debugging much easier.

## Choose a display mode

- `block` starts on a new line and normally fills available inline space.
- `inline` flows within text and does not accept all box sizing behavior in the same way.
- `inline-block` flows inline but accepts width and height.
- `flex` and `grid` create layout containers for children.
- `hidden` sets `display: none`, removing the element from layout and the accessibility tree in typical browser behavior.

```html
<nav class="flex items-center gap-4">
  <a href="/">Home</a>
  <a href="/docs">Docs</a>
</nav>
```

Use flex or grid for structured navigation rather than inserting repeated spaces into text.

## Position an element

The basic position utilities reflect CSS `position` values: `static`, `relative`, `absolute`, `fixed`, and `sticky`. A common pattern makes a parent the positioning context and places a badge in its corner:

```html
<div class="relative inline-block">
  <img class="size-16 rounded-full" src="avatar.jpg" alt="Profile">
  <span class="absolute right-0 bottom-0 size-4 rounded-full border-2 border-white bg-emerald-500" aria-label="Online"></span>
</div>
```

`relative` keeps the parent in normal flow but establishes a reference for the absolute child. `absolute` removes the badge from normal flow. `right-0 bottom-0` align it to the lower-right corner.

Fixed elements are positioned relative to the viewport and can cover content. Sticky elements participate in normal flow until reaching their scroll threshold. Use them carefully and verify that they do not hide headings or controls.

## Understand stacking and z-index

Utilities such as `z-10` set stack order, but z-index does not act as a universal “put this above everything” switch. Stacking contexts can be created by positioned elements and other CSS properties. A child cannot escape its parent's stacking context merely by using a very large number. Inspect the actual ancestor structure if a menu appears behind another panel.

## Handle overflow

`overflow-hidden` clips content that extends outside a box. `overflow-auto` adds scrolling when necessary, and `overflow-x-auto` limits that behavior to the horizontal axis:

```html
<div class="overflow-x-auto rounded-lg border">
  <table class="min-w-[42rem]">...</table>
</div>
```

The wrapper lets a wide table scroll on narrow screens instead of forcing the whole page wider. Make sure keyboard users can reach and scroll the region when needed, and avoid clipping focus outlines or important content.

## Visibility and accessibility

`invisible` hides an element while preserving its layout space. `hidden` removes it from layout. For text intended only for screen readers, use the documented `sr-only` utility; do not use `hidden` because that also hides it from assistive technology.

```html
<button aria-label="Close" class="rounded p-2 focus-visible:outline-2">
  <span aria-hidden="true">×</span>
</button>
```

In a real project, use a proper icon and a reliable accessible name. The example illustrates that visual content and accessible labeling are separate responsibilities.

## Keep layout predictable

Start with normal document flow, then choose flex or grid for relationships between siblings. Use absolute positioning for small overlays or decorations, not to position every page element. When content clips unexpectedly, inspect the nearest ancestor with `overflow-*`. When a panel overlaps another, inspect position, stacking context, and z-index together.

## Exercises and answers

### Exercise 1
What does `relative` do to an element's normal layout?

**Answer:** It remains in normal flow, but can establish a positioning context for absolutely positioned descendants.

### Exercise 2
Which utility is useful for allowing a wide table to scroll horizontally?

**Answer:** Put `overflow-x-auto` on a wrapper around the table; the table may also need an appropriate minimum width.

### Exercise 3
How do `hidden` and `invisible` differ?

**Answer:** `hidden` removes the element from layout with `display: none`; `invisible` hides its painting while keeping its layout space.

### Exercise 4
Why might `z-50` still appear behind another item?

**Answer:** The element may be inside a lower stacking context. Its z-index is compared within that context rather than globally against every element.

## Challenge: make an image badge

Place an image and a small status indicator at its lower-right corner. The indicator must remain anchored to the image as the layout moves.

**One possible solution:**

```html
<div class="relative size-20">
  <img class="size-full rounded-full object-cover" src="avatar.jpg" alt="Jordan Lee">
  <span class="absolute right-0 bottom-0 size-5 rounded-full border-2 border-white bg-emerald-600" aria-hidden="true"></span>
</div>
```

The outer `relative` wrapper anchors the absolute indicator. The indicator's decorative circle is hidden from assistive technology because it has no additional text; if status matters, include a text label elsewhere or provide an accessible description.

## Key takeaways

- Use normal flow, flex, and grid before reaching for absolute positioning.
- `relative` can anchor an absolute child without removing the parent from flow.
- Overflow controls clipping and scroll behavior.
- `hidden` removes layout space; `invisible` preserves it.
- z-index must be understood together with stacking contexts.

## References

- [Display](https://tailwindcss.com/docs/display)
- [Position](https://tailwindcss.com/docs/position)
- [Overflow](https://tailwindcss.com/docs/overflow)
- [Visibility](https://tailwindcss.com/docs/visibility)
- [Z-index](https://tailwindcss.com/docs/z-index)