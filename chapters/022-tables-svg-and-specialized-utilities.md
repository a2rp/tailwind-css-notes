# Chapter 022: Tables, SVG, and Specialized Utilities

Some interfaces use utilities for content that does not fit neatly into the usual card, text, or grid examples. Tables, SVG icons, media sizing, and list markers each have their own styling needs. Tailwind can control their appearance, but semantic HTML and correct source markup still matter.

## Style a data table accessibly

A data table should communicate column and row relationships. Use table elements rather than arranging text with spaces:

```html
<div class="overflow-x-auto rounded-lg border border-slate-200">
  <table class="w-full min-w-[36rem] border-collapse text-left text-sm">
    <caption class="p-3 text-left font-semibold">Monthly signups</caption>
    <thead class="bg-slate-100 text-slate-900">
      <tr>
        <th class="p-3 font-semibold" scope="col">Month</th>
        <th class="p-3 text-right font-semibold" scope="col">New users</th>
      </tr>
    </thead>
    <tbody class="divide-y divide-slate-200">
      <tr>
        <th class="p-3 font-medium" scope="row">January</th>
        <td class="p-3 text-right tabular-nums">128</td>
      </tr>
    </tbody>
  </table>
</div>
```

The outer wrapper allows horizontal scrolling on a narrow screen. The caption names the table, and scoped headers help users understand each cell. Keep the table's semantic structure even when you customize its colors and spacing.

## Work with SVG icons

SVG is markup for vector graphics. Tailwind can style an inline SVG with fill, stroke, and sizing utilities:

```html
<svg class="size-5 fill-none stroke-current text-indigo-700" viewBox="0 0 24 24" aria-hidden="true">
  <path d="m5 12 4 4L19 6" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
</svg>
```

`stroke-current` uses the current text color. The `text-indigo-700` utility therefore sets the stroke color. Inline SVG is convenient when a component needs to inherit its color from surrounding text. For decorative icons, `aria-hidden="true"` keeps the graphic out of the accessible name; a button still needs a meaningful label.

For an icon that communicates meaning independently, provide an accessible name or nearby text. Do not assume that a path shape is announced correctly by assistive technology.

## Images and object fitting

An image has intrinsic dimensions and aspect ratio. Utilities such as `aspect-*`, `object-cover`, and `object-contain` control the frame and how the image fits:

```html
<img class="aspect-video w-full rounded-xl object-cover" src="landscape.jpg" alt="A lake beneath a mountain at sunrise">
```

`object-cover` fills the frame and may crop the image. `object-contain` shows the entire image but may leave empty space. Choose based on whether the full image or a consistent frame matters more.

## Lists and markers

Use semantic list elements and customize their markers or spacing. A list of instructions remains a list even if the default marker is hidden:

```html
<ul class="list-disc space-y-2 pl-6 marker:text-indigo-700">
  <li>Install the build integration.</li>
  <li>Import Tailwind in the stylesheet.</li>
  <li>Start the development server.</li>
</ul>
```

Avoid removing visual markers from a list unless another cue preserves the grouping.

## Special-purpose controls

Tailwind also provides utilities for table layout, caption placement, SVG fill/stroke, accent colors, cursor behavior, and other CSS details. Search by CSS property when you need a specific behavior. It is usually clearer to use a narrow utility for one property than to add a complex custom class with an unclear name.

## Exercises and answers

### Exercise 1
Why should a wide table be placed in an `overflow-x-auto` wrapper?

**Answer:** On narrow screens it can scroll horizontally without forcing the entire page to overflow.

### Exercise 2
What does `stroke-current` do in the SVG example?

**Answer:** It uses the current text color for the SVG stroke, so the `text-indigo-700` class controls the icon color.

### Exercise 3
When should you use `object-cover`?

**Answer:** When the image should fill its frame consistently and cropping is acceptable. Use `object-contain` when showing the entire image is more important.

### Exercise 4
What should an icon-only button include?

**Answer:** A meaningful accessible name, such as an `aria-label` or visually hidden text, because the icon shape alone may not communicate the action.

## Challenge: make a responsive comparison table

Build a small two-column table with a caption, column headers, row headers, readable zebra striping, and horizontal scrolling for narrow screens.

**One possible solution:**

```html
<div class="overflow-x-auto rounded-lg border">
  <table class="w-full min-w-[32rem] border-collapse text-left">
    <caption class="p-3 font-semibold">Plan comparison</caption>
    <thead class="bg-slate-100">
      <tr><th class="p-3" scope="col">Plan</th><th class="p-3" scope="col">Storage</th></tr>
    </thead>
    <tbody>
      <tr class="odd:bg-white even:bg-slate-50">
        <th class="p-3 font-medium" scope="row">Starter</th><td class="p-3">5 GB</td>
      </tr>
      <tr class="odd:bg-white even:bg-slate-50">
        <th class="p-3 font-medium" scope="row">Team</th><td class="p-3">100 GB</td>
      </tr>
    </tbody>
  </table>
</div>
```

Check that the caption and headers remain visible when scrolling, and that the alternating row color is subtle enough to preserve contrast.

## Key takeaways

- Style semantic table elements instead of simulating a table with spaces.
- SVG can inherit a color through `currentColor`.
- Decorative icons should not create noisy accessible names; action buttons still need labels.
- Choose `object-cover` or `object-contain` based on whether cropping is acceptable.
- Responsive wrappers help specialized content fit smaller screens.

## References

- [Table layout](https://tailwindcss.com/docs/table-layout)
- [Caption side](https://tailwindcss.com/docs/caption-side)
- [SVG fill](https://tailwindcss.com/docs/fill)
- [SVG stroke](https://tailwindcss.com/docs/stroke)
- [Object fit](https://tailwindcss.com/docs/object-fit)