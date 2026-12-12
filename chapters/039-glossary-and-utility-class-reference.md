# Chapter 039: Glossary and Utility-Class Reference

Use this glossary as a quick reminder, not a replacement for the official documentation. Utility names and defaults can change between major versions, and theme customization can add or change available values.

## Core terms

| Term | Meaning |
|---|---|
| Utility class | A small class that applies a focused CSS style, such as `p-4` or `font-bold`. |
| Variant | A condition prefix such as `hover:`, `md:`, or `dark:`. |
| Theme variable | A named design token declared in Tailwind v4 with `@theme`. |
| Source detection | Tailwind's process for scanning files and finding complete class candidates. |
| Arbitrary value | A bracketed value for a one-off CSS value, such as `w-[37rem]`. |
| Preflight | Tailwind's normalized base styles that reset many browser defaults. |
| Build integration | The Vite, PostCSS, CLI, or framework tool that processes Tailwind. |
| CSS cascade | Browser rules that determine which declaration wins when styles conflict. |
| Responsive breakpoint | A viewport threshold that can activate a prefixed utility. |
| Design token | A named, reusable design value such as a color, spacing, or type scale. |
| Semantic HTML | Elements whose tags express purpose, such as `<button>`, `<nav>`, and `<main>`. |
| Focus-visible | A browser state used to show focus when it should be visibly indicated, commonly for keyboard input. |
| Container query | A condition based on an element's container size rather than the viewport. |
| `@source` | A directive to include source paths that automatic detection misses. |
| `@utility` | A directive to register a custom utility. |
| `@custom-variant` | A directive to define a reusable style condition. |
| `@reference` | A directive to make Tailwind definitions available to isolated styles without duplicate output. |

## Frequently used utility families

| Goal | Example | What it does |
|---|---|---|
| Display | `block`, `flex`, `grid`, `hidden` | Selects the layout/display behavior. |
| Spacing | `p-4`, `mt-3`, `gap-4` | Adds padding, margin, or space between children. |
| Sizing | `w-full`, `max-w-4xl`, `size-10` | Controls width, maximum width, or equal dimensions. |
| Typography | `text-lg`, `font-semibold`, `leading-7` | Controls font size, weight, and line height. |
| Color | `bg-slate-50`, `text-slate-900` | Controls background and foreground color. |
| Border | `border`, `rounded-lg` | Adds an edge and changes corner radius. |
| Flex/grid | `items-center`, `grid-cols-3` | Aligns items or sets grid tracks. |
| State | `hover:bg-blue-800` | Applies a utility on hover. |
| Responsive | `md:grid-cols-2` | Applies the utility at a viewport breakpoint and above. |
| Dark mode | `dark:bg-slate-950` | Applies the utility when the configured dark variant matches. |
| Motion | `motion-reduce:transition-none` | Changes behavior for a reduced-motion preference. |

## A reliable way to interpret an unfamiliar class

1. Identify prefixes before the final utility, such as `md:` or `hover:`.
2. Look up the utility by CSS property in the official docs.
3. Check whether the value comes from a theme token or is arbitrary.
4. Confirm the source file is scanned and the stylesheet is loaded.
5. Inspect computed CSS if the result differs from expectation.

Example:

```text
md:hover:bg-brand-700
```

This class combines a viewport condition, a hover condition, and a themed background color. It applies the background utility only when both variant conditions match.

## Practice and answers

### Exercise 1
In `lg:text-xl`, which part is the variant and which part is the utility?

**Answer:** `lg:` is the responsive variant; `text-xl` is the font-size utility.

### Exercise 2
What does `@source` solve?

**Answer:** It tells Tailwind to scan an additional source location that automatic detection did not include.

### Exercise 3
What is the difference between `gap-4` and `p-4`?

**Answer:** `gap-4` spaces children in a flex/grid layout; `p-4` adds padding inside one element's box.

### Exercise 4
How should you resolve an unfamiliar utility instead of guessing?

**Answer:** Search the official docs by CSS property and confirm the syntax for the installed Tailwind version.

## Challenge: decode a class list

Explain this class list in plain language:

```html
<div class="flex flex-col gap-4 rounded-xl border bg-white p-5 md:flex-row dark:bg-slate-900">
```

**Answer:** The element is a flex container arranged vertically by default, with a gap between children. It has rounded corners, a border, a white background, and internal padding. At the medium breakpoint it switches to a horizontal row. When dark mode is active, its background becomes slate-900.

## Key takeaways

- A utility describes a CSS effect; a variant describes when it applies.
- Theme and source configuration influence available generated classes.
- Responsive prefixes are conditions, not separate mobile-only styles.
- The official docs and browser computed styles are the best lookup tools.

## References

- [Tailwind CSS documentation](https://tailwindcss.com/docs)
- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives)
- [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Styling with utility classes](https://tailwindcss.com/docs/styling-with-utility-classes)
