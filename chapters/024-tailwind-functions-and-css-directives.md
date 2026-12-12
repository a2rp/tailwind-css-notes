# Chapter 024: Tailwind Functions and CSS Directives

Tailwind v4 uses CSS directives and build-time functions to connect theme values, source files, custom utilities, and variants to the compiler. They look like CSS syntax but are interpreted during Tailwind's build. Use this chapter as a map; the official functions-and-directives reference is the final source for exact syntax.

## Core directives at a glance

| Directive | Purpose |
|---|---|
| `@import "tailwindcss"` | Load Tailwind's CSS entry point. |
| `@theme` | Declare design tokens that participate in Tailwind's theme system. |
| `@source` | Include source files that automatic detection misses. |
| `@utility` | Register a custom utility that can work with variants. |
| `@variant` | Apply a Tailwind variant inside a custom CSS rule. |
| `@custom-variant` | Define a reusable project-specific variant. |
| `@apply` | Inline existing utility declarations into custom CSS. |
| `@reference` | Make theme definitions available in isolated styles without duplicating generated CSS. |
| `@config` and `@plugin` | Load legacy JavaScript configuration or plugins for compatibility. |

Each directive solves a distinct problem. Avoid using one simply because another project uses it.

## Theme and source examples

```css
@import "tailwindcss";

@theme {
  --color-brand-700: oklch(0.42 0.16 255);
}

@source "../packages/ui/src";
```

`@theme` makes the color available to Tailwind's theme system, while `@source` tells Tailwind to scan a shared component directory. The relative source path is resolved from the stylesheet declaring it.

## Custom utilities and variants

A custom utility can be registered with `@utility`:

```css
@utility tab-4 {
  tab-size: 4;
}
```

A custom variant can describe an application state or theme selector:

```css
@custom-variant theme-midnight (&:where([data-theme="midnight"] *));
```

This can enable classes such as `theme-midnight:bg-slate-950`. Use custom variants for a repeated condition, not for a one-off selector.

`@variant` can apply an existing variant inside custom CSS:

```css
.card {
  background: white;

  @variant dark {
    background: black;
  }
}
```

## Apply a theme value in CSS

Tailwind's `--spacing()` build-time function calculates a value from the configured spacing scale:

```css
.panel {
  margin: --spacing(4);
}
```

The `--alpha()` function can adjust a theme color's opacity:

```css
.overlay {
  background-color: --alpha(var(--color-slate-950) / 50%);
}
```

These are build-time helpers, not ordinary browser functions. Use CSS variables directly when appropriate, and avoid copying deprecated `theme()` examples into new v4 stylesheets unless you are maintaining legacy code. The official guide marks `theme()` as deprecated in favor of CSS theme variables.

## `@reference` for isolated styles

Framework components can have isolated stylesheets, such as CSS modules or Vue/Svelte style blocks. Those files may need Tailwind theme values, custom utilities, or variants. Add a reference to the main stylesheet without outputting Tailwind's CSS a second time:

```vue
<style>
@reference "../../app.css";

.title {
  @apply text-2xl font-bold;
}
</style>
```

The path is an example; set it relative to the isolated stylesheet. If the project uses only the default theme with no custom definitions, the official guide also describes referencing the Tailwind package directly.

## Compatibility directives

`@config` can load a legacy JavaScript config, and `@plugin` can load a legacy JavaScript plugin. These can help migrate incrementally, but CSS-based features and legacy config options do not all map one-to-one. Review the compatibility section and migration guide before relying on older options such as a JavaScript safelist.

## Exercises and answers

### Exercise 1
Which directive registers a custom utility that can work with variants?

**Answer:** `@utility`.

### Exercise 2
Which directive tells Tailwind to scan an additional directory?

**Answer:** `@source`.

### Exercise 3
Why use `@reference` in an isolated Vue or CSS module style block?

**Answer:** It makes theme values, custom utilities, and variants available without duplicating Tailwind's generated CSS in the output.

### Exercise 4
What should new v4 code use instead of the deprecated `theme()` function where possible?

**Answer:** CSS theme variables, as recommended by the official documentation.

## Challenge: document a custom token and utility

Add a custom brand color and a custom utility for `text-wrap: balance`, then use both in a heading.

**One possible solution:**

```css
@import "tailwindcss";

@theme {
  --color-brand-700: oklch(0.42 0.16 255);
}

@utility text-balance {
  text-wrap: balance;
}
```

```html
<h1 class="text-balance text-3xl font-bold text-brand-700">A balanced, branded heading</h1>
```

Run the project's build and confirm the classes are generated. A custom utility should be created only if the property is reused or the class gives the team a clearer vocabulary; Tailwind may already provide a built-in utility for some CSS properties.

## Key takeaways

- Tailwind directives are compiler instructions written in CSS syntax.
- Use `@theme` for design tokens, `@source` for missed source files, and `@utility` for reusable custom utilities.
- `@reference` helps isolated styles reuse Tailwind definitions without duplicate output.
- `@config` and `@plugin` support legacy setups; verify migration compatibility.
- Prefer current CSS theme variables over deprecated configuration access patterns.

## References

- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives)
- [Theme variables](https://tailwindcss.com/docs/theme)
- [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide)