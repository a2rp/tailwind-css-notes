# Chapter 028: Vue, Svelte, Astro, and Other Framework Workflows

Tailwind's utility classes work in many component frameworks because its compiler scans source text rather than depending on one UI library. The integration details do differ: each framework has a build pipeline, CSS entry point, and component-style behavior. Start with the official guide for the framework and version you use.

## Common framework pattern

Most integrations follow the same broad sequence:

1. Install Tailwind and the integration package or plugin.
2. Register the integration with the framework's build tool.
3. Import Tailwind in the CSS entry used by the app.
4. Add complete utility strings to templates or components.
5. Run the framework's development command and inspect the page.

Do not assume that a Vite plugin setup is correct for every framework simply because the framework uses Vite internally. Framework-specific conventions may change where CSS should be imported or how component styles are compiled.

## Vue templates

Vue templates use the HTML `class` attribute:

```vue
<template>
  <article class="rounded-xl border border-slate-200 p-5">
    <h2 class="text-xl font-bold">Vue with Tailwind</h2>
    <p class="mt-2 text-slate-600">Utilities can style a single-file component.</p>
  </article>
</template>
```

Keep full class names in the template or in explicit maps. Avoid constructing names from string fragments. If styles are scoped in a `<style>` block and need Tailwind utilities through `@apply` or variants, use the documented `@reference` approach to make the main theme and custom definitions available without duplicating the generated CSS.

```vue
<style>
@reference "../../app.css";

.title {
  @apply text-2xl font-bold;
}
</style>
```

The relative path shown is only an example; resolve it from the component stylesheet.

## Svelte components

Svelte components also use ordinary class attributes:

```svelte
<script>
  let count = 0;
</script>

<button class="rounded bg-indigo-700 px-4 py-2 text-white" on:click={() => count += 1}>
  Clicked {count} times
</button>
```

Event syntax may vary with the Svelte version, so use the framework's current docs for event handling. The Tailwind classes only style the button. They do not implement the component's state.

For component-local style blocks, consult the Tailwind docs for `@reference` and the framework guide. Avoid duplicating Tailwind's full generated stylesheet in each component.

## Astro components and content

Astro pages can contain HTML-like templates, framework islands, and content from files. Confirm that every directory containing class names is scanned. If a component package or generated content is outside the detected paths, register it through `@source` as described in Chapter 007.

When using a framework component inside an Astro page, determine which tool owns the CSS build and import Tailwind only through the intended application pipeline. Multiple independent CSS pipelines can produce duplicate or incomplete output.

## CSS modules and isolated styles

A CSS module or scoped style block may compile separately from the main stylesheet. If it uses `@apply` or `@variant`, it may need a reference to the main CSS file:

```css
@reference "../styles/app.css";

.heading {
  @apply text-2xl font-bold text-slate-900;
}
```

This reference provides theme, utility, and variant definitions without adding the referenced stylesheet's output a second time. Keep the file path accurate and check framework-specific syntax.

## Framework-specific debugging

- Confirm which CSS file is the true application entry.
- Read the framework guide for the installed Tailwind major version.
- Check source detection for templates and shared packages.
- Check whether scoped or module styles need `@reference`.
- Verify the framework's development server actually processes the CSS.
- Avoid copying configuration from another framework without understanding which build tool owns it.

## Exercises and answers

### Exercise 1
Do all frameworks use exactly the same Tailwind installation steps?

**Answer:** No. They share a general pattern, but packages, plugin registration, CSS entry points, and scoped-style behavior differ. Use the matching official guide.

### Exercise 2
Should Vue or Svelte component templates use complete utility class strings?

**Answer:** Yes. Complete strings are easier for Tailwind's source scanner to detect; avoid building class names from fragments.

### Exercise 3
Why might a component CSS module need `@reference`?

**Answer:** It may compile separately and need access to Tailwind's theme values, custom utilities, and variants. `@reference` provides them without duplicating the generated stylesheet.

### Exercise 4
What should you check if utilities work in an app page but not in imported components?

**Answer:** Verify that component source files are in Tailwind's detection scope and that the app's build pipeline processes the stylesheet containing Tailwind.

## Challenge: inspect a framework integration

In a Vue, Svelte, or Astro practice app, identify the Tailwind package, the build integration, the CSS import, and at least one source file containing utilities. Write down how the dev server processes each piece.

**Sample answer structure:**

```text
Framework and version: [your installed version]
Tailwind version: [confirmed package version]
Build integration: [Vite plugin, PostCSS, or framework-specific setup]
CSS entry: [path imported by the application]
Utility source: [template/component path]
Special handling: [source path or @reference if required]
```

Fill this in from the project rather than guessing. Then change a class, rebuild, and confirm the browser reflects it.

## Key takeaways

- Tailwind can style many frameworks, but installation remains framework-specific.
- Templates commonly use complete utility strings in a `class` attribute.
- Isolated style blocks may need `@reference` to reuse theme and utility definitions.
- Source detection must include imported component packages and template directories.
- Determine which build system owns the CSS before changing configuration.

## References

- [Framework installation guides](https://tailwindcss.com/docs/installation/framework-guides)
- [Functions and directives: `@reference`](https://tailwindcss.com/docs/functions-and-directives)
- [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Vue documentation](https://vuejs.org/guide/)
- [Svelte documentation](https://svelte.dev/docs)
- [Astro documentation](https://docs.astro.build/)