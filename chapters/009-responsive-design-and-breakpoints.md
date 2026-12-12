# Chapter 009: Responsive Design and Breakpoints

Responsive design means a page remains usable at different viewport sizes. Tailwind makes this practical by letting you apply a utility only when a viewport matches a breakpoint. The default responsive approach is mobile-first: unprefixed utilities apply first, and breakpoint-prefixed utilities override or extend them at wider sizes.

## Start with the smallest layout

This example stacks cards by default and places them in two columns at the medium breakpoint:

```html
<section class="grid grid-cols-1 gap-4 md:grid-cols-2">
  <article class="rounded-lg border p-5">First card</article>
  <article class="rounded-lg border p-5">Second card</article>
</section>
```

`grid-cols-1` is the base layout. `md:grid-cols-2` takes effect when the viewport reaches the medium breakpoint. It does not mean “only on tablets”; it means “at this minimum width and above.”

## Common default breakpoints

Tailwind v4's default viewport breakpoints are based on `rem` values:

| Prefix | Default minimum width |
|---|---:|
| `sm:` | 40rem |
| `md:` | 48rem |
| `lg:` | 64rem |
| `xl:` | 80rem |
| `2xl:` | 96rem |

The browser's root font size affects how `rem` corresponds to pixels. You can change or extend breakpoints using theme variables, so always verify your project's actual theme before treating these as universal fixed pixel values.

## Add only the changes that are needed

You do not need to repeat every utility at every breakpoint. Add a prefix only when the layout changes:

```html
<main class="mx-auto max-w-6xl px-4 py-8 sm:px-6 lg:px-8">
  <h1 class="text-2xl font-bold sm:text-3xl lg:text-4xl">Course catalog</h1>
  <div class="mt-6 grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
    <!-- cards -->
  </div>
</main>
```

The content gets more horizontal padding on wider screens, the heading grows, and the card grid adds columns at larger widths. The same content remains present at every size.

## Responsive visibility and ordering

You can show or hide elements at breakpoints, but hiding content can make important information unavailable. Prefer rearranging content when possible. For example, a navigation menu might collapse into a separate accessible control on narrow screens; it should not simply disappear with no alternative.

Utilities such as `hidden`, `block`, and `flex` can be responsive:

```html
<p class="block md:hidden">Compact navigation</p>
<p class="hidden md:block">Full navigation</p>
```

In a real app, both alternatives must be implemented so assistive technology and keyboard users can use the right interaction. Tailwind only changes CSS display; it does not create a mobile menu button or toggle state.

## Test content, not just widths

When a layout breaks, the cause may be content length, not just viewport width. Test long names, translated labels, larger browser zoom, and narrow screens. Use your browser's responsive mode and try widths between breakpoints too. A layout should not be tested only at the exact named breakpoint sizes.

## Container queries

Viewport breakpoints answer “How wide is the browser?” Container queries answer “How much space does this component's parent provide?” This can help a reusable card adapt when placed in a narrow sidebar or a wide content panel. Tailwind provides container-query utilities, but begin with viewport breakpoints until the page's responsive behavior is clear. Use container queries when the component truly needs to respond to its own available space.

## Customize a breakpoint

Tailwind v4 theme variables can define a custom breakpoint:

```css
@import "tailwindcss";

@theme {
  --breakpoint-3xl: 120rem;
}
```

This makes a `3xl:` variant available in the generated utilities. Agree on breakpoints across the project before adding custom values; a unique breakpoint per component makes layouts harder to reason about.

## Exercises and answers

### Exercise 1
What does `md:grid-cols-2` mean?

**Answer:** Use a two-column grid at the medium breakpoint and wider, while the unprefixed utilities describe the smaller-screen base.

### Exercise 2
Does `sm:` mean “mobile phone size only”?

**Answer:** No. It is a minimum-width condition. The utility remains active at wider breakpoints unless another utility overrides it.

### Exercise 3
Write a class list for one column by default and three columns at `lg` and above.

**Answer:** `grid grid-cols-1 lg:grid-cols-3`.

### Exercise 4
Why should you test intermediate widths and long content?

**Answer:** Real content can wrap or overflow between the named breakpoints; checking only preset sizes can miss those problems.

## Challenge: responsive product grid

Create a product grid that uses one column on small screens, two columns from `sm`, and four columns from `lg`. Keep a gap and center the content in a wide container.

**One possible solution:**

```html
<section class="mx-auto max-w-7xl px-4 py-8">
  <div class="grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-4">
    <article class="rounded-xl border p-4">Product one</article>
    <article class="rounded-xl border p-4">Product two</article>
    <article class="rounded-xl border p-4">Product three</article>
    <article class="rounded-xl border p-4">Product four</article>
  </div>
</section>
```

Check the layout at narrow phone width, just below and above the `sm` breakpoint, and on a wide desktop. Ensure the content remains readable when zoomed.

## Key takeaways

- Tailwind responsive variants are mobile-first minimum-width conditions.
- Unprefixed classes define the base; prefixed classes add changes at larger widths.
- Keep content usable instead of hiding important information at small sizes.
- Test long content, zoom, and widths between breakpoints.
- Customize shared breakpoints intentionally through theme variables.

## References

- [Responsive design](https://tailwindcss.com/docs/responsive-design)
- [Theme variables](https://tailwindcss.com/docs/theme)
- [Container queries](https://tailwindcss.com/docs/responsive-design#container-queries)