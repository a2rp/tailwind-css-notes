# Chapter 015: Flexbox, Alignment, and Order

Flexbox arranges items along one axis at a time. Use it for a row of controls, a navigation bar, a card header, or a vertical stack that needs to distribute space. Tailwind utilities expose the same concepts as CSS flex properties.

## Start a flex layout

```html
<div class="flex items-center gap-3">
  <img class="size-10 rounded-full" src="avatar.jpg" alt="">
  <div>
    <p class="font-semibold">Morgan Chen</p>
    <p class="text-sm text-slate-600">Project owner</p>
  </div>
</div>
```

`flex` makes the element a flex container. Its direct children become flex items. `items-center` aligns them across the cross axis, and `gap-3` provides consistent space between them.

## Main axis versus cross axis

With `flex-row` (the default direction), the main axis runs horizontally and the cross axis runs vertically. With `flex-col`, the main axis runs vertically and the cross axis runs horizontally. This distinction helps explain why `justify-*` and `items-*` change meaning when direction changes.

```html
<div class="flex flex-col items-start gap-2 md:flex-row md:items-center">
  <h2 class="font-bold">Quarterly review</h2>
  <span class="text-sm text-slate-600">Updated today</span>
</div>
```

The items stack on small screens and line up horizontally at the medium breakpoint.

## Alignment and distribution

- `justify-start`, `justify-center`, `justify-between`, and related utilities control the main-axis distribution.
- `items-start`, `items-center`, `items-end`, and `items-stretch` control the cross-axis alignment.
- `self-*` aligns one item differently from its siblings.
- `content-*` affects multiple flex lines when wrapping creates several rows.

A common header pattern uses `justify-between`:

```html
<header class="flex items-center justify-between gap-4">
  <a href="/" class="font-bold">Field Notes</a>
  <a href="/account" class="rounded bg-slate-900 px-3 py-2 text-white">Account</a>
</header>
```

If the children are wider than the available space, `justify-between` does not magically make them fit. Consider wrapping, reducing content, or changing the layout at a breakpoint.

## Control growth, shrinking, and wrapping

Flex items can grow to take extra room, shrink when space is limited, or wrap onto another line. Tailwind has utilities such as `grow`, `shrink-0`, and `basis-*` for these choices.

```html
<div class="flex gap-3">
  <input class="min-w-0 grow rounded border px-3 py-2" placeholder="Search">
  <button class="shrink-0 rounded bg-blue-700 px-4 py-2 text-white">Search</button>
</div>
```

`grow` lets the input use leftover width; `shrink-0` protects the button from becoming too narrow. `min-w-0` is often useful because flex children have an automatic minimum size that can otherwise cause long content to overflow.

Use `flex-wrap` for collections of tags or controls that may need another line:

```html
<ul class="flex flex-wrap gap-2">
  <li class="rounded-full bg-slate-100 px-3 py-1">Design</li>
  <li class="rounded-full bg-slate-100 px-3 py-1">Frontend</li>
  <li class="rounded-full bg-slate-100 px-3 py-1">Accessibility</li>
</ul>
```

## Use order carefully

Order utilities can rearrange visual order, but changing visual order does not necessarily change keyboard or screen-reader reading order. Keep the document order logical. Use responsive ordering only when there is a clear benefit and verify focus sequence.

## Exercises and answers

### Exercise 1
In a row flex layout, what does `items-center` align?

**Answer:** It aligns items on the cross axis, which is vertical for a row direction.

### Exercise 2
What does `justify-between` do in a row header?

**Answer:** It distributes available space between flex items along the main axis, placing the first and last items toward opposite ends when there is space.

### Exercise 3
Why might a long input need `min-w-0 grow`?

**Answer:** `grow` lets it consume available space; `min-w-0` allows it to shrink below its automatic content-based minimum so it does not force overflow.

### Exercise 4
Should `order-*` be used to fix every mismatch between visual and reading order?

**Answer:** No. Prefer a logical DOM order. Visual reordering can make keyboard and assistive-technology navigation confusing.

## Challenge: responsive action bar

Build a row with a title, supporting text, and a button. Stack them on a narrow screen; align them in one row on medium screens. The button should not shrink too small.

**One possible solution:**

```html
<div class="flex flex-col gap-4 rounded-xl border p-5 md:flex-row md:items-center md:justify-between">
  <div>
    <h2 class="font-bold text-slate-900">Export report</h2>
    <p class="text-sm text-slate-600">Download the latest monthly data.</p>
  </div>
  <button class="shrink-0 rounded-lg bg-indigo-700 px-4 py-2 font-semibold text-white">
    Export CSV
  </button>
</div>
```

Resize the viewport and verify the content does not overflow. If the button label is dynamic, test the longest expected label.

## Key takeaways

- Flexbox arranges children on a main axis and cross axis.
- `justify-*` distributes on the main axis; `items-*` aligns on the cross axis.
- Use `grow`, `shrink-0`, `basis-*`, and `flex-wrap` to manage available space.
- Keep logical DOM order even when visual order changes.
- `min-w-0` can prevent flex children from overflowing because of long content.

## References

- [Flex direction](https://tailwindcss.com/docs/flex-direction)
- [Justify content](https://tailwindcss.com/docs/justify-content)
- [Align items](https://tailwindcss.com/docs/align-items)
- [Flex](https://tailwindcss.com/docs/flex)
- [Flex wrap](https://tailwindcss.com/docs/flex-wrap)
- [MDN: Basic concepts of flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox)