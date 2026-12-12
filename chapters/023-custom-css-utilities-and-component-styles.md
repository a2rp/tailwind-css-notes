# Chapter 023: Custom CSS, Utilities, and Component Styles

Tailwind gives you a large set of useful utilities, but real projects sometimes need a custom selector, a component style, or a utility for a property the framework does not include. Tailwind is designed to work with ordinary CSS; the goal is to choose the clearest tool for the job.

## Write ordinary CSS when it is clearer

A simple custom selector can live beside the Tailwind import:

```css
@import "tailwindcss";

.article-copy > p + p {
  margin-block-start: 1rem;
}
```

Use this when the rule describes a meaningful relationship between elements and would be awkward to repeat as classes. Keep selectors scoped so the style does not unintentionally affect unrelated parts of the site.

## Create a custom utility with `@utility`

In v4, the `@utility` directive defines a utility that participates in Tailwind's utility system and variants:

```css
@import "tailwindcss";

@utility content-auto {
  content-visibility: auto;
}
```

You can then use it like a utility and combine it with variants where appropriate:

```html
<section class="content-auto">Long article section</section>
```

Use custom utilities for reusable, single-purpose styles. A complex component with many declarations is usually better represented as a component in your framework or a scoped CSS class, rather than one very long utility name.

## Use `@apply` selectively

`@apply` inserts existing utility declarations into a custom CSS rule:

```css
@import "tailwindcss";

.button-primary {
  @apply rounded-lg bg-indigo-700 px-4 py-2 font-semibold text-white;
}
```

```html
<button class="button-primary">Continue</button>
```

This can help style a third-party element that cannot accept classes or keep a small shared component style in CSS. It can also hide the design details from the markup and make style relationships harder to trace. In component-based applications, a reusable Button component may be clearer than a CSS class using `@apply`.

When using CSS modules or isolated style blocks, the stylesheet may not automatically know the theme variables and custom definitions from the main Tailwind entry. Tailwind's `@reference` directive can make those definitions available without duplicating generated CSS; see the official docs for framework-specific examples.

## Keep the class string readable

Class strings describe the visual composition near the component markup. Group layout, spacing, typography, and state styles consistently:

```html
<article class="flex flex-col gap-3 rounded-xl border border-slate-200 p-5 hover:border-indigo-400">
  <h2 class="text-lg font-semibold text-slate-900">Workspace</h2>
  <p class="text-slate-600">Organize a group of related pages.</p>
</article>
```

Do not prematurely extract every element into a custom class. Extract a pattern when it is repeated, named, or owned by a shared component system. When a one-off element has only a few utilities, leaving them inline can be the simplest option.

## Avoid specificity battles

Combining many custom selectors, `@apply`, important declarations, and inline utility classes can make the cascade difficult to understand. Choose a clear ownership model for each component. If a utility appears ineffective, inspect the computed CSS and selector specificity before adding more overrides.

## Exercises and answers

### Exercise 1
When is an ordinary CSS selector a good choice?

**Answer:** When it expresses a meaningful relationship or complex rule more clearly than repeating a long list of utilities, such as styling consecutive paragraphs in an article.

### Exercise 2
What does `@utility` provide?

**Answer:** It defines a reusable custom utility that participates in Tailwind's utility generation and can work with variants.

### Exercise 3
Name one reasonable use for `@apply`.

**Answer:** Styling a third-party element that cannot receive utility classes, or composing a small reusable CSS rule where the team intentionally prefers CSS ownership.

### Exercise 4
Why should you avoid putting every utility into a custom class with `@apply`?

**Answer:** It hides styling near the markup and can add another abstraction without improving reuse. A component or a direct class string may be clearer.

## Challenge: choose a style ownership approach

A project has a shared primary button used in multiple React pages. Decide whether to copy utilities, create a shared component, or create a CSS class. Explain the choice and show a small implementation.

**One possible solution:** Use a shared React component so the visual style and button behavior are maintained together:

```jsx
function PrimaryButton({ children, ...props }) {
  return (
    <button
      className="rounded-lg bg-indigo-700 px-4 py-2 font-semibold text-white hover:bg-indigo-800 focus-visible:outline-2 focus-visible:outline-offset-2"
      {...props}
    >
      {children}
    </button>
  );
}
```

This keeps the class recipe in one place and still uses utilities directly. For a plain static site or a third-party element, a scoped CSS class using `@apply` may be more suitable. The best choice depends on the project's component architecture.

## Key takeaways

- Tailwind works alongside ordinary CSS.
- Use `@utility` for reusable single-purpose custom utilities.
- Use `@apply` for focused cases rather than wrapping every class string.
- Framework components are often the best abstraction for repeated interactive UI.
- Avoid building overlapping CSS ownership and specificity layers.

## References

- [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles)
- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives)
- [Styling with utility classes](https://tailwindcss.com/docs/styling-with-utility-classes)