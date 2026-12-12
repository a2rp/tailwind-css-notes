# Chapter 030: Building a Theme and Design System

A design system is a shared set of visual values, components, and rules that keep an application coherent. Tailwind helps express those choices through theme variables, utility classes, and reusable components. A useful system is small enough to understand and flexible enough to support real screens.

## Start with design decisions

Before creating tokens, identify the roles your interface needs:

- **Surfaces:** page background, cards, menus, inputs.
- **Text:** primary, supporting, disabled, and inverse text.
- **Actions:** primary and secondary actions, links, focus states.
- **Status:** success, warning, error, and informational messages.
- **Spacing and shape:** a small scale for gaps, padding, and corner radius.
- **Typography:** body, display, and code families or sizes.

Do not create a token just because a CSS value exists. Create one when it has shared meaning or repeated use.

## Define a small Tailwind v4 theme

```css
@import "tailwindcss";

@theme {
  --color-brand-50: oklch(0.97 0.02 255);
  --color-brand-700: oklch(0.42 0.16 255);
  --color-surface: oklch(1 0 0);
  --color-foreground: oklch(0.18 0.02 255);
  --font-display: "Avenir Next", sans-serif;
  --radius-card: 1rem;
}
```

The color and font tokens connect to generated utilities such as `bg-brand-50`, `text-foreground`, and `font-display`. Confirm token namespaces and generated class names in the official theme docs.

Use them consistently:

```html
<article class="rounded-card bg-surface p-6 text-foreground">
  <h2 class="font-display text-xl font-bold">Project overview</h2>
  <p class="mt-2 text-slate-600">A clear, consistent card pattern.</p>
</article>
```

In a real system, define muted text and semantic action tokens as well. This example keeps the list small enough to demonstrate the idea.

## Separate primitives from semantic roles

A primitive palette has values such as brand blue 700. A semantic layer explains how those values are used, such as action, surface, or danger. Small projects can use a compact palette directly. Larger projects benefit from semantic roles because a theme change can remap roles without changing every component.

Avoid names like `color1` or `specialGray`. Choose names people can understand in a review. Document when to use a token and when not to use it.

## Coordinate light and dark themes

A dark theme should change semantic surfaces and text together. Chapter 011 explains the `dark:` variant and manual theme state. If a system supports several themes, store roles such as `surface` and `foreground` in CSS variables and map them consistently to theme utilities. Test every component in each supported theme rather than assuming a token remains readable after a palette change.

## Establish component rules

A design system should explain more than colors. Write simple conventions such as:

- Cards use one of two documented padding sizes.
- Primary buttons have a visible focus outline.
- Body text uses a readable line height and maximum measure.
- Status color is paired with a written status label.
- Responsive layouts use agreed breakpoints.

Then use components for repeated behavior such as buttons, form fields, alerts, and navigation. Keep one-off layout decisions in the page when they do not represent shared behavior.

## Keep the system maintainable

Review tokens with real screens and content. Remove unused values, avoid duplicate meanings, and check that token names do not hide inconsistent design choices. A token change can affect many routes, so use screenshots or visual regression checks when a shared theme changes.

## Exercises and answers

### Exercise 1
What is the difference between a primitive color token and a semantic color token?

**Answer:** A primitive names a palette value, such as brand blue 700. A semantic token names a role, such as primary action or surface, which can map to different palette values in different themes.

### Exercise 2
Should every one-off color become a design token?

**Answer:** No. Tokens are most useful for repeated values or values with shared design meaning.

### Exercise 3
Name three design system decisions beyond color.

**Answer:** Spacing scale, typography, border radius, focus behavior, responsive breakpoints, component variants, or status treatment are valid examples.

### Exercise 4
Why test dark mode after changing a theme variable?

**Answer:** The variable may affect many components, and a combination that was readable in one theme could lose contrast in another.

## Challenge: define a starter UI theme

Create a small theme with a brand color, surface and foreground roles, a display font, and a card radius. Use at least three tokens in a page section.

**One possible solution:**

```css
@import "tailwindcss";

@theme {
  --color-brand-700: oklch(0.42 0.16 255);
  --color-surface: white;
  --color-foreground: oklch(0.18 0.02 255);
  --font-display: "Avenir Next", sans-serif;
  --radius-card: 1rem;
}
```

```html
<section class="rounded-card bg-surface p-6 text-foreground">
  <h2 class="font-display text-2xl font-bold">Team workspace</h2>
  <a class="mt-4 inline-block font-semibold text-brand-700 underline" href="/team">
    Open workspace
  </a>
</section>
```

Validate the generated utility names, check contrast, and ask a teammate to identify when each token should be used. If those rules are unclear, improve the names or add documentation.

## Key takeaways

- A design system combines named values, components, and usage rules.
- Theme variables create a shared vocabulary for utilities.
- Semantic roles make larger theme changes easier to manage.
- Document spacing, typography, responsive, and accessibility conventions too.
- Test shared token changes across real components and themes.

## References

- [Theme variables](https://tailwindcss.com/docs/theme)
- [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles)
- [Dark mode](https://tailwindcss.com/docs/dark-mode)
- [Colors](https://tailwindcss.com/docs/colors)