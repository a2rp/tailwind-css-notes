# Chapter 025: Preflight, Base Styles, and Resets

Tailwind includes Preflight, a set of base styles that normalizes browser defaults. This gives utility classes a more predictable starting point across browsers. It also explains why a plain heading or list may look less decorated than you expect when you first install Tailwind.

## What a reset changes

Browsers provide default margins, heading sizes, list markers, and form-control fonts. Preflight removes or normalizes many of these defaults. As a result:

- Headings do not automatically appear large and bold; use text-size and font-weight utilities.
- Lists may not show their usual markers or indentation; add list styles intentionally.
- Elements share a more predictable box-sizing model.
- Borders and form controls receive normalized baseline behavior.
- Images and other replaced elements have sensible baseline display rules.

The goal is not to remove meaning from HTML. An `<h1>` is still a top-level heading even if its size is not visually enlarged. A `<ul>` remains a list even if you choose a custom marker style.

## Style semantic elements intentionally

```html
<article class="prose-copy">
  <h1 class="text-3xl font-bold tracking-tight">Getting started</h1>
  <p class="mt-4 leading-7 text-slate-700">Tailwind resets browser styles so you can choose the visual treatment.</p>
  <ul class="mt-4 list-disc space-y-2 pl-6">
    <li>Keep semantic structure.</li>
    <li>Add deliberate styles.</li>
  </ul>
</article>
```

The heading's meaning comes from `<h1>`, not its class list. Utility classes determine its appearance. The list is still a list, even though its marker and spacing are explicitly styled.

## Do not confuse reset with missing CSS

If every heading appears plain, that may be the expected Preflight baseline. If your utility classes also appear to do nothing, inspect the generated stylesheet and build setup. Preflight is loaded by Tailwind's import; there is no need to add a separate reset library unless the project's design system intentionally requires it.

## Adding your own base styles

Global base styles can establish defaults that apply across the application. Keep them modest and document the intent. For example, you might set a font on the body while continuing to style component-specific type with utilities:

```css
@import "tailwindcss";

@layer base {
  body {
    font-family: system-ui, sans-serif;
  }
}
```

Use the CSS layering model and the version-specific docs for the right place to add base rules. Avoid broad rules such as `h1 { all: unset; }` unless you understand the accessibility and cascade consequences.

## Forms and browser consistency

Form controls have browser-specific details. Tailwind's reset helps normalize them, but a styled form still needs labels, validation messages, and visible focus. Test actual controls in the browsers your project supports. A text input, select, checkbox, and file input may need different styling decisions.

## Exercises and answers

### Exercise 1
Why might an `<h1>` appear similar in size to a paragraph after installing Tailwind?

**Answer:** Preflight normalizes browser heading defaults. Add an explicit font-size and weight utility while keeping the semantic `<h1>` element.

### Exercise 2
Does removing a list marker change the element's semantic meaning?

**Answer:** No. A `<ul>` or `<ol>` remains a semantic list even when its marker is styled or hidden.

### Exercise 3
Should you install another reset library automatically when Tailwind is present?

**Answer:** No. Tailwind already includes Preflight. Add another reset only if the project's design system has a deliberate reason and you understand the interaction.

### Exercise 4
What should a styled form still provide beyond appearance?

**Answer:** Programmatic labels, clear validation and error messaging, keyboard access, and visible focus treatment.

## Challenge: restore intentional document hierarchy

Style an article with a clear heading, paragraph spacing, and a bulleted list, while keeping semantic HTML.

**One possible solution:**

```html
<article class="mx-auto max-w-prose p-5">
  <h1 class="text-3xl font-bold text-slate-950">A thoughtful reset</h1>
  <p class="mt-4 leading-7 text-slate-700">A reset creates a consistent base, but the page still needs intentional typography.</p>
  <h2 class="mt-8 text-xl font-semibold">Remember</h2>
  <ul class="mt-3 list-disc space-y-2 pl-6 text-slate-700">
    <li>Keep semantic headings.</li>
    <li>Style lists when the design needs markers.</li>
  </ul>
</article>
```

Inspect the DOM to confirm the heading order and list structure. Then temporarily remove the classes and notice the reset baseline separately from the document semantics.

## Key takeaways

- Preflight normalizes browser defaults for a consistent starting point.
- Semantic HTML remains meaningful when default visual styles are reset.
- Add deliberate typography and list styling where needed.
- Avoid stacking reset libraries without a project reason.
- Forms still need labels, validation, keyboard support, and visible focus.

## References

- [Preflight](https://tailwindcss.com/docs/preflight)
- [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles)
- [Tailwind installation overview](https://tailwindcss.com/docs/installation)