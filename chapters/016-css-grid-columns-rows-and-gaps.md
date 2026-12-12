# Chapter 016: CSS Grid, Columns, Rows, and Gaps

CSS Grid is useful for two-dimensional layouts: you can manage both rows and columns. Tailwind utilities make it convenient to define a grid, set its tracks, create gaps, and control how children span across the layout.

## Create a grid

```html
<div class="grid grid-cols-3 gap-4">
  <div class="rounded border p-4">One</div>
  <div class="rounded border p-4">Two</div>
  <div class="rounded border p-4">Three</div>
</div>
```

`grid` creates a grid container, `grid-cols-3` creates three equal columns, and `gap-4` adds space between both rows and columns. Grid items fill the cells according to the normal placement algorithm.

## Build responsive grids

```html
<section class="grid grid-cols-1 gap-5 sm:grid-cols-2 xl:grid-cols-4">
  <!-- product cards -->
</section>
```

The base layout has one column. It becomes two columns at `sm` and four at `xl`. Always test that each card fits at the narrowest relevant size and that text does not overflow.

## Span rows and columns

An item can occupy more than one track:

```html
<div class="grid grid-cols-3 gap-4">
  <aside class="row-span-2 rounded bg-slate-100 p-4">Sidebar</aside>
  <main class="col-span-2 rounded border p-4">Main area</main>
  <section class="col-span-2 rounded border p-4">More content</section>
</div>
```

`row-span-2` uses two rows and `col-span-2` uses two columns. If spans cause unexpected placement, inspect the grid overlay in browser developer tools and check the number of explicit tracks.

## Define flexible tracks

A common goal is to create columns that share available space. Tailwind offers standard column-count utilities, and arbitrary values can express a specific CSS track definition:

```html
<div class="grid grid-cols-[repeat(auto-fit,minmax(15rem,1fr))] gap-5">
  <!-- cards of at least about 15rem, fitting as many tracks as available -->
</div>
```

This uses CSS Grid's `repeat`, `auto-fit`, and `minmax` capabilities. Arbitrary CSS values should be used when they make the layout clearer or enable a useful pattern; for common cases, built-in utilities and responsive breakpoints are easier to maintain.

## Align items inside tracks

Grid alignment utilities can control the grid's content distribution and item alignment. For example, `items-start` aligns cell content to the start of its area, while `place-items-center` centers items on both axes. Do not use centering automatically; text-heavy content is often easier to read when aligned to the start.

```html
<div class="grid min-h-40 place-items-center rounded-lg bg-slate-100">
  <p>Centered message</p>
</div>
```

## Grid versus flexbox

Use grid when the relationship between rows and columns matters, such as a product gallery or dashboard. Use flexbox when items mainly need to flow along one axis, such as a toolbar. Both can work together: a grid can arrange page regions, while a flex container aligns a card's button and label.

## Exercises and answers

### Exercise 1
Which utility turns an element into a grid container?

**Answer:** `grid`.

### Exercise 2
What does `grid-cols-1 md:grid-cols-3` do?

**Answer:** It uses one column at the base size and three columns from the medium breakpoint upward.

### Exercise 3
Which utility lets an item span two columns?

**Answer:** `col-span-2`.

### Exercise 4
When is grid a better initial choice than flexbox?

**Answer:** When the layout is naturally two-dimensional and both rows and columns need deliberate relationships, such as a gallery or dashboard.

## Challenge: build a responsive feature grid

Create three feature cards that appear one per row on small screens and three per row at `md`. Give them equal gaps and a subtle border.

**One possible solution:**

```html
<section class="grid grid-cols-1 gap-4 md:grid-cols-3">
  <article class="rounded-xl border border-slate-200 p-5">
    <h2 class="font-bold">Fast search</h2>
    <p class="mt-2 text-slate-600">Find the item you need.</p>
  </article>
  <article class="rounded-xl border border-slate-200 p-5">
    <h2 class="font-bold">Saved views</h2>
    <p class="mt-2 text-slate-600">Return to useful filters.</p>
  </article>
  <article class="rounded-xl border border-slate-200 p-5">
    <h2 class="font-bold">Team sharing</h2>
    <p class="mt-2 text-slate-600">Keep everyone aligned.</p>
  </article>
</section>
```

Resize the page and inspect whether card content stays balanced. If descriptions vary in length, do not force equal heights unless the visual design requires them.

## Key takeaways

- Grid arranges content in rows and columns.
- Use `grid-cols-*`, `gap-*`, and span utilities to build common layouts.
- Responsive grid definitions can adapt columns to available space.
- Flexbox and grid complement each other; choose by the layout relationship.
- Use arbitrary track definitions only when they provide a clear benefit.

## References

- [Grid template columns](https://tailwindcss.com/docs/grid-template-columns)
- [Grid column](https://tailwindcss.com/docs/grid-column)
- [Grid template rows](https://tailwindcss.com/docs/grid-template-rows)
- [Gap](https://tailwindcss.com/docs/gap)
- [MDN: CSS Grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)