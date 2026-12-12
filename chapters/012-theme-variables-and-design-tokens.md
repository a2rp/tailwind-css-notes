# Chapter 012: Theme Variables and Design Tokens

A design token is a named value used consistently across an interface. Examples include a brand color, a display font, a standard radius, or a breakpoint. Tailwind CSS v4 uses the `@theme` directive to define theme variables in CSS. These variables do more than hold values: recognized theme namespaces tell Tailwind which utility classes and variants to make available.

## Define custom theme values

```css
@import "tailwindcss";

@theme {
  --color-brand-50: oklch(0.97 0.02 250);
  --color-brand-700: oklch(0.42 0.16 255);
  --font-display: "Avenir Next", sans-serif;
  --radius-card: 1rem;
}
```

The `--color-*` names create color utilities such as `bg-brand-700` and `text-brand-700`. The font token provides a `font-display` utility. Radius tokens also follow the theme naming rules; check the reference docs for the exact namespace behavior and generated utility names for the installed version.

Use the tokens in markup:

```html
<section class="rounded-card bg-brand-50 p-6">
  <h1 class="font-display text-2xl font-bold text-brand-700">Brand dashboard</h1>
</section>
```

When a theme value changes, all components using that token can update together. This is more maintainable than repeating the same arbitrary hex color in many class strings.

## Theme variables versus ordinary CSS variables

An ordinary CSS custom property is available to CSS declarations:

```css
:root {
  --notice-bg: #eff6ff;
}

.notice {
  background-color: var(--notice-bg);
}
```

A Tailwind `@theme` variable belongs to Tailwind's theme system and may create matching utilities and variants according to its namespace. Use `@theme` for reusable design values you want to access through Tailwind utilities. Use an ordinary custom property for a local implementation value that does not need to create a utility.

CSS variables can also be referenced directly in utilities when appropriate:

```html
<div class="bg-(--notice-bg) p-4">Notice</div>
```

Check the official syntax for the exact utility and value form. Variable references are useful when runtime styles or an external theme system supplies the value.

## Choose meaningful names

A raw value says what it is; a semantic name says what it means. For example:

- `--color-blue-700` describes a color in a scale.
- `--color-action` communicates its role in the product.
- `--color-surface` communicates a background role.

A small personal demo can use simple names. A growing application benefits from tokens such as `action`, `surface`, `foreground`, `muted`, and `danger`, especially when light and dark themes differ. Document the token meaning so future contributors do not use an action color for unrelated decoration.

## Keep the system intentional

Do not create a new token for every one-off value. A healthy token system gives the team a small set of approved choices. If a design needs a unique value once, an arbitrary value may be simpler; if the same value recurs or has a design role, make it a token. Review unused tokens periodically.

## Theme variables and CSS variables in JavaScript

Theme values are emitted as CSS custom properties and can be read by CSS. In JavaScript, a runtime can inspect a computed style when that is truly required:

```js
const styles = getComputedStyle(document.documentElement);
const actionColor = styles.getPropertyValue("--color-brand-700").trim();
```

Prefer CSS styling when possible. Reading a variable in JavaScript can be useful for a canvas or visualization API, but it creates a runtime dependency and should not replace ordinary utility classes for normal page elements.

## Exercises and answers

### Exercise 1
What is the purpose of `@theme` in a Tailwind v4 stylesheet?

**Answer:** It declares design tokens in Tailwind's theme system. Recognized variable namespaces can make corresponding utility classes or variants available.

### Exercise 2
When would you choose an ordinary CSS custom property instead of an `@theme` token?

**Answer:** Use an ordinary custom property for a local CSS value that does not need to generate Tailwind utilities. Use `@theme` for shared design values that should participate in Tailwind's utility vocabulary.

### Exercise 3
Why might `--color-action` be more useful than repeating a specific hex value?

**Answer:** It names the color's role. A palette change can update the token once while preserving consistent use across components.

### Exercise 4
Should every unique spacing value become a theme token?

**Answer:** No. Create tokens for repeated or meaningful values. A one-off value may be more clearly represented as a local utility or custom property.

## Challenge: create a mini brand palette

Define two brand colors and one display font token, then use them on a page heading and a call-to-action button.

**One possible solution:**

```css
@import "tailwindcss";

@theme {
  --color-ocean-100: oklch(0.94 0.04 230);
  --color-ocean-700: oklch(0.42 0.12 235);
  --font-display: "Avenir Next", sans-serif;
}
```

```html
<main class="p-8">
  <h1 class="font-display text-3xl font-bold text-ocean-700">Ocean Journal</h1>
  <button class="mt-4 rounded-lg bg-ocean-700 px-5 py-3 font-semibold text-white">
    Explore stories
  </button>
</main>
```

Check the generated styles in the browser and make sure text contrast remains readable. The specific color values are examples; adjust them for the real brand palette and test contrast.

## Key takeaways

- Theme variables are shared named design values.
- Tailwind v4's `@theme` directive connects recognized variables to utility generation.
- Ordinary CSS variables remain useful for local values and runtime-driven theming.
- Prefer semantic names for values with a product role.
- Keep the token set useful and small rather than adding every one-off number.

## References

- [Theme variables](https://tailwindcss.com/docs/theme)
- [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles)
- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives)