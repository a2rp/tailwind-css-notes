# Chapter 036: Capstone - Responsive Dashboard

In this project, combine semantic markup, spacing, typography, responsive grid, and state styling to build a small dashboard. The goal is not to use the most classes possible. The goal is to make the same information easy to use on a phone and a large screen.

## Plan the structure

The dashboard contains a header, navigation links, a page title, summary cards, and a recent-activity list. Use a real `<header>`, `<nav>`, `<main>`, and list elements. On narrow screens, the navigation and cards should stack. At larger widths, the cards should form a row and the activity panel can sit beside a secondary panel.

## Build the page shell

```html
<div class="min-h-screen bg-slate-50 text-slate-950">
  <header class="border-b border-slate-200 bg-white">
    <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
      <a href="/" class="font-bold tracking-tight">Northstar</a>
      <nav aria-label="Main navigation" class="flex gap-4 text-sm font-medium">
        <a class="text-indigo-700 underline" href="/dashboard" aria-current="page">Dashboard</a>
        <a class="text-slate-600 hover:text-slate-950" href="/reports">Reports</a>
      </nav>
    </div>
  </header>

  <main class="mx-auto max-w-7xl px-4 py-8 sm:px-6 lg:px-8">
    <div class="mb-6">
      <p class="text-sm font-semibold text-indigo-700">Workspace</p>
      <h1 class="mt-1 text-3xl font-bold tracking-tight">Overview</h1>
      <p class="mt-2 max-w-prose text-slate-600">A quick view of the team's recent activity.</p>
    </div>

    <section aria-label="Key metrics" class="grid grid-cols-1 gap-4 sm:grid-cols-2 xl:grid-cols-4">
      <article class="rounded-xl border border-slate-200 bg-white p-5 shadow-sm">
        <h2 class="text-sm font-medium text-slate-600">Open tasks</h2>
        <p class="mt-2 text-3xl font-bold">18</p>
      </article>
      <article class="rounded-xl border border-slate-200 bg-white p-5 shadow-sm">
        <h2 class="text-sm font-medium text-slate-600">Completed</h2>
        <p class="mt-2 text-3xl font-bold">42</p>
      </article>
      <article class="rounded-xl border border-slate-200 bg-white p-5 shadow-sm">
        <h2 class="text-sm font-medium text-slate-600">Team members</h2>
        <p class="mt-2 text-3xl font-bold">7</p>
      </article>
      <article class="rounded-xl border border-slate-200 bg-white p-5 shadow-sm">
        <h2 class="text-sm font-medium text-slate-600">Next review</h2>
        <p class="mt-2 text-xl font-bold">Friday</p>
      </article>
    </section>

    <div class="mt-6 grid grid-cols-1 gap-6 lg:grid-cols-3">
      <section class="rounded-xl border border-slate-200 bg-white p-5 lg:col-span-2" aria-labelledby="activity-heading">
        <h2 id="activity-heading" class="text-lg font-bold">Recent activity</h2>
        <ul class="mt-4 divide-y divide-slate-200">
          <li class="py-3"><p class="font-medium">Morgan updated the design brief</p><p class="mt-1 text-sm text-slate-600">Today at 10:20 AM</p></li>
          <li class="py-3"><p class="font-medium">Asha completed the onboarding checklist</p><p class="mt-1 text-sm text-slate-600">Yesterday</p></li>
          <li class="py-3"><p class="font-medium">The team added a new milestone</p><p class="mt-1 text-sm text-slate-600">Monday</p></li>
        </ul>
      </section>
      <aside class="rounded-xl border border-indigo-200 bg-indigo-50 p-5">
        <h2 class="font-bold text-indigo-950">Next step</h2>
        <p class="mt-2 text-sm text-indigo-900">Review the open tasks and assign an owner.</p>
        <a class="mt-4 inline-block rounded font-semibold text-indigo-800 underline focus-visible:outline-2 focus-visible:outline-offset-2" href="/tasks">View tasks</a>
      </aside>
    </div>
  </main>
</div>
```

This is static HTML. In a framework, you would render repeated metric cards from data and ensure the content is real. The layout uses one column by default, then more columns at wider breakpoints. The activity section spans two of the three desktop columns.

## Improve the result step by step

1. Replace sample figures with real or clearly labeled demo data.
2. Check heading hierarchy and navigation labels.
3. Resize to a narrow viewport and inspect wrapping.
4. Tab through every link and confirm focus is visible.
5. Test 200% zoom and a long activity description.
6. Add dark mode only after the light layout and color roles are solid.
7. Verify text and status colors meet contrast goals.

## Exercises and answers

### Exercise 1
Which element labels the primary content area?

**Answer:** `<main>`.

### Exercise 2
Why does the summary section use `grid-cols-1 sm:grid-cols-2 xl:grid-cols-4`?

**Answer:** It stacks cards on narrow screens, adds two columns at `sm`, and uses four columns at `xl`.

### Exercise 3
Why does the activity section have an `aria-labelledby` reference?

**Answer:** It associates the section with its visible heading so assistive technology can identify the region.

### Exercise 4
What should be tested besides the desktop appearance?

**Answer:** Narrow layout, keyboard focus, zoom, longer content, contrast, and responsive behavior at intermediate widths.

## Challenge: personalize the dashboard

Add one metric of your own, a link to a real destination, and an empty state for when the activity list has no items. Keep the layout semantic and keyboard-friendly.

**Sample empty-state answer:**

```html
<li class="rounded-lg bg-slate-50 p-4 text-slate-700">
  <p class="font-medium">No activity yet</p>
  <p class="mt-1 text-sm">New updates will appear here.</p>
</li>
```

Make sure the empty state is inside the activity list and does not pretend that work has occurred. For a real dashboard, data and loading logic belong in the application layer; Tailwind classes only define presentation.

## Review checklist

- Semantic landmarks and correct heading order.
- Single-column layout is useful at narrow widths.
- Cards and activity content do not overflow.
- Navigation and actions work by keyboard.
- Focus is visible and link text is descriptive.
- Sample metrics are clearly demo data if not live.

## References

- [Responsive design](https://tailwindcss.com/docs/responsive-design)
- [Grid template columns](https://tailwindcss.com/docs/grid-template-columns)
- [Spacing and sizing](https://tailwindcss.com/docs/padding)
- [Hover, focus, and other states](https://tailwindcss.com/docs/hover-focus-and-other-states)