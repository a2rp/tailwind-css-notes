# Chapter 040: Final Review and Practice Challenges

You have now worked through the setup, utility vocabulary, responsive layouts, states, themes, framework integrations, accessibility, debugging, and production workflow. This chapter ties those ideas together with a repeatable method and several short challenges with answers.

## A reliable workflow for a new page

1. **Understand the content.** Identify the actual heading, navigation, action, data, and status information.
2. **Choose semantic HTML.** Use landmarks, headings, lists, buttons, links, labels, and table semantics for their intended purpose.
3. **Sketch the small layout first.** Decide how the page should behave at narrow widths before expanding to larger screens.
4. **Choose layout primitives.** Use flexbox for one-dimensional alignment and grid for rows and columns.
5. **Apply spacing and typography.** Use a consistent scale and comfortable line length.
6. **Add interaction states.** Include hover when useful, visible keyboard focus, disabled/error states, and reduced-motion handling.
7. **Check source and build.** Confirm complete class strings are detected and the correct stylesheet is loaded.
8. **Test in the browser.** Inspect responsive sizes, zoom, themes, long content, and keyboard navigation.
9. **Build for production.** Run the project's actual production command and inspect the output.

## Challenge 1: responsive card collection

Build a card list with one column on mobile, two at medium width, and three at wide width. Cards need a title, description, and link.

**Answer:**

```html
<section class="grid grid-cols-1 gap-5 md:grid-cols-2 xl:grid-cols-3">
  <article class="rounded-xl border border-slate-200 bg-white p-5">
    <h2 class="text-lg font-bold">Learn the basics</h2>
    <p class="mt-2 text-slate-600">Practice a small set of layout utilities.</p>
    <a class="mt-4 inline-block font-medium text-indigo-700 underline focus-visible:outline-2" href="/basics">Open lesson</a>
  </article>
  <!-- Repeat cards with meaningful, unique content. -->
</section>
```

The grid starts with one column and expands at the chosen breakpoints. Each link has a visible affordance and keyboard focus style.

## Challenge 2: stateful accessible button

Create a real button with hover and keyboard focus styles, and show a disabled appearance when it is unavailable.

**Answer:**

```html
<button type="button" disabled class="cursor-not-allowed rounded-lg bg-slate-300 px-4 py-2 font-semibold text-slate-600">
  Saving unavailable
</button>
```

The `disabled` attribute provides actual button state; the classes only style it. For an enabled button, add a hover color and a clear `focus-visible:` outline. Do not use a cursor style alone to communicate disabled behavior.

## Challenge 3: avoid dynamic class construction

A component wants `bg-green-100` for `success` and `bg-red-100` for `error`. Write a detectable mapping.

**Answer:**

```jsx
const toneClasses = {
  success: "bg-green-100 text-green-950",
  error: "bg-red-100 text-red-950",
};

const toneClass = toneClasses[tone] ?? "bg-slate-100 text-slate-900";
return <div className={`rounded p-4 ${toneClass}`}>{message}</div>;
```

Each full class appears in source. Add a visible status label or message so meaning does not depend only on color.

## Challenge 4: debug a missing utility

A class works in a local HTML file but not in a component imported from a shared package. Write an investigation plan.

**Answer:**

1. Confirm the class is a supported, correctly spelled utility.
2. Confirm the shared package source file is included by Tailwind's scanning rules.
3. Register the package path using `@source` if automatic detection misses it.
4. Confirm the CSS entry imports Tailwind and the application loads that stylesheet.
5. Run the build and inspect generated and computed CSS.
6. Check for a conflicting declaration if the rule exists but is crossed out.

## Challenge 5: review theme and accessibility

A card uses a light background and dark text, but in dark mode the background changes to slate-900 while the text remains dark. What should be corrected?

**Answer:** Add a matching light/dark foreground pair and test the contrast in both themes, including links, borders, and focus indicators. Do not assume the dark surface is readable with the light-theme text color.

## Self-review checklist

- Can you explain what each major class in the page does?
- Does the markup use semantic elements?
- Does content reflow at narrow widths and increased zoom?
- Are focus, error, disabled, and reduced-motion states considered?
- Are colors readable in every supported theme?
- Are class strings complete and source files detected?
- Does the production build succeed?
- Are browser requirements and package versions documented?
- Do chapter references and README navigation work?

## Continue learning

Tailwind and browser standards continue to evolve. Recheck official documentation when upgrading, especially for installation, compatibility, source detection, and migration behavior. Keep examples small, test them in your app, and treat accessibility and maintainability as part of the styling work rather than a later pass.

## References

- [Tailwind CSS documentation](https://tailwindcss.com/docs)
- [Tailwind CSS upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
- [Tailwind CSS compatibility](https://tailwindcss.com/docs/compatibility)
- [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)