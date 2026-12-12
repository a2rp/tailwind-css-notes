# Chapter 037: Capstone - Accessible Marketing Site with Dark Mode

This capstone combines a landing-page layout, responsive utilities, interaction states, dark mode, and accessibility checks. The sample uses the default `dark:` behavior that follows the system preference. If your application has a manual switch, configure the dark variant and toggle selector as described in Chapter 011.

## Plan the page

The page includes a header, a main hero, a primary link, a feature section, and a footer. Keep the content hierarchy meaningful and make the primary action clear. Use utility classes for responsive layout and for light/dark color pairs.

## Example page

```html
<div class="min-h-screen bg-white text-slate-950 dark:bg-slate-950 dark:text-white">
  <header class="border-b border-slate-200 dark:border-slate-800">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-4 sm:px-6">
      <a href="/" class="font-bold tracking-tight focus-visible:outline-2 focus-visible:outline-offset-4">BrightPath</a>
      <nav aria-label="Main navigation" class="flex items-center gap-4 text-sm">
        <a class="text-slate-700 underline hover:text-indigo-700 dark:text-slate-300 dark:hover:text-indigo-300" href="#features">Features</a>
        <a class="rounded-lg bg-indigo-700 px-3 py-2 font-semibold text-white hover:bg-indigo-800 focus-visible:outline-2 focus-visible:outline-offset-2 dark:bg-indigo-500 dark:hover:bg-indigo-400" href="#start">Get started</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="mx-auto grid max-w-6xl grid-cols-1 items-center gap-10 px-4 py-16 sm:px-6 md:py-24 lg:grid-cols-2">
      <div>
        <p class="font-semibold text-indigo-700 dark:text-indigo-300">A calmer way to learn</p>
        <h1 class="mt-3 text-4xl font-bold tracking-tight sm:text-5xl">Make steady progress, one lesson at a time.</h1>
        <p class="mt-5 max-w-prose leading-7 text-slate-700 dark:text-slate-300">BrightPath gives learners a clear plan, useful practice, and a place to see what they have completed.</p>
        <a id="start" class="mt-7 inline-flex rounded-lg bg-indigo-700 px-5 py-3 font-semibold text-white transition-colors hover:bg-indigo-800 focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-indigo-700 motion-reduce:transition-none dark:bg-indigo-500 dark:hover:bg-indigo-400" href="/signup">Create a free account</a>
      </div>
      <div class="rounded-2xl border border-slate-200 bg-slate-50 p-6 shadow-sm dark:border-slate-800 dark:bg-slate-900">
        <p class="text-sm font-semibold text-slate-600 dark:text-slate-300">This week</p>
        <p class="mt-2 text-3xl font-bold">3 lessons</p>
        <p class="mt-2 text-slate-600 dark:text-slate-300">Small steps add up. Your next lesson is ready when you are.</p>
      </div>
    </section>

    <section id="features" class="border-t border-slate-200 bg-slate-50 py-14 dark:border-slate-800 dark:bg-slate-900">
      <div class="mx-auto max-w-6xl px-4 sm:px-6">
        <h2 class="text-2xl font-bold">A simple learning routine</h2>
        <div class="mt-6 grid grid-cols-1 gap-4 md:grid-cols-3">
          <article class="rounded-xl border border-slate-200 bg-white p-5 dark:border-slate-700 dark:bg-slate-950">
            <h3 class="font-semibold">Clear lessons</h3><p class="mt-2 text-slate-600 dark:text-slate-300">Know what to study next.</p>
          </article>
          <article class="rounded-xl border border-slate-200 bg-white p-5 dark:border-slate-700 dark:bg-slate-950">
            <h3 class="font-semibold">Useful practice</h3><p class="mt-2 text-slate-600 dark:text-slate-300">Learn by trying small tasks.</p>
          </article>
          <article class="rounded-xl border border-slate-200 bg-white p-5 dark:border-slate-700 dark:bg-slate-950">
            <h3 class="font-semibold">Visible progress</h3><p class="mt-2 text-slate-600 dark:text-slate-300">See the work you have completed.</p>
          </article>
        </div>
      </div>
    </section>
  </main>

  <footer class="border-t border-slate-200 px-4 py-6 text-sm text-slate-600 dark:border-slate-800 dark:text-slate-300">
    <p class="mx-auto max-w-6xl">BrightPath — learn at your own pace.</p>
  </footer>
</div>
```

The page uses a two-column hero at wide widths and stacked content on smaller screens. Every major surface has a light and dark color. The primary action has hover and focus styles; reduced-motion users do not receive the color transition.

## Review the dark palette

The default system-based dark variant is helpful when users expect their system preference to control the page. If you use a manual switch, configure the selector and make the button update that state. A class on its own does not create a working toggle.

Check primary text, supporting copy, borders, links, focus rings, and buttons in both themes. Do not rely only on a screenshot: tab through controls, zoom in, and use a contrast checker.

## Exercises and answers

### Exercise 1
What changes the sample page's dark theme by default?

**Answer:** The default `dark:` variant follows the user's `prefers-color-scheme` setting.

### Exercise 2
Does `hover:bg-indigo-800` make the action accessible by keyboard?

**Answer:** No. Hover is pointer feedback. The example separately includes focus-visible styling for keyboard users.

### Exercise 3
Why do feature cards set both background and text colors in dark mode?

**Answer:** Changing only the outer page background could leave cards with poor contrast or the wrong surface treatment.

### Exercise 4
What should happen to nonessential movement for a reduced-motion user?

**Answer:** It should be removed or simplified using a reduced-motion variant while preserving the interaction's meaning.

## Challenge: add a theme control

Add a manual theme toggle. Document how your app adds or removes a root class or data attribute and configure the Tailwind dark variant to match. Make sure the control has an accessible name and works without relying on color alone.

**Sample plan:**

1. Add the class-based `@custom-variant dark ...` directive or the documented data-attribute equivalent.
2. Render a real button with text such as “Use dark theme” and an accurate state description.
3. Toggle the root theme selector from application logic.
4. Persist the choice only if desired and initialize it early enough to avoid a flash.
5. Test keyboard operation, screen-reader name/state, and both color palettes.

The UI code depends on your framework, so implement the event using that framework's current conventions rather than pasting framework-specific code into plain HTML.

## Review checklist

- Semantic landmarks and heading order are correct.
- Navigation and primary action are keyboard accessible.
- Focus is visible in both themes.
- Supporting text and borders remain visible in both themes.
- Page reflows at narrow width and increased zoom.
- Reduced-motion preference is respected.
- Theme behavior is clear and does not depend on hover alone.

## References

- [Dark mode](https://tailwindcss.com/docs/dark-mode)
- [Responsive design](https://tailwindcss.com/docs/responsive-design)
- [Hover, focus, and other states](https://tailwindcss.com/docs/hover-focus-and-other-states)
- [W3C Web Accessibility Initiative](https://www.w3.org/WAI/fundamentals/)