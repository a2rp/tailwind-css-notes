# Chapter 001: Introduction and Learning Roadmap

## What Tailwind CSS is

Tailwind CSS is a CSS framework built around small, single-purpose utility classes. You place classes on HTML elements to describe their appearance and layout. Instead of writing a new CSS selector for every button, card, and heading, you combine reusable utilities such as `rounded-lg`, `p-4`, `font-bold`, and `text-slate-800`.

```html
<button class="rounded-lg bg-blue-600 px-4 py-2 font-semibold text-white">
  Save changes
</button>
```

The classes above add rounded corners, a blue background, horizontal and vertical padding, a heavier font, and white text. The browser still renders ordinary HTML and CSS. Tailwind helps author and generate that CSS; it does not replace HTML, the browser, or JavaScript.

## How it works at a high level

In the common build setup, Tailwind scans source files such as HTML and component templates, looks for complete class names, and generates the CSS needed by those classes. Your build tool then writes the result to a stylesheet that your page loads. This build step is why a class can appear in your markup yet do nothing if Tailwind is not installed or the file is not included in source detection.

A useful beginner mental model is:

1. Write semantic HTML or component markup.
2. Add Tailwind utility classes to describe presentation.
3. Run the project's build or development command.
4. Load the generated stylesheet in the browser and check the result.

Tailwind is often used with React, Vue, Svelte, Astro, Laravel, and plain HTML. The integration differs by build tool, so use the installation guide for the actual project rather than copying commands blindly.

## What you will learn

The course begins with the small amount of HTML and CSS knowledge that makes the examples easier to understand. It then builds from installation and utility-class reading into responsive design, states such as hover and focus, dark mode, theme variables, layout, typography, and visual effects. Later chapters cover custom CSS, accessibility, framework use, production output, migration, and capstone interfaces.

You do not have to memorize every utility. Learn how to read a class, use the official documentation, and inspect the page in browser developer tools. Tailwind's class names are a vocabulary; understanding CSS concepts such as flexbox, grid, padding, and color makes that vocabulary much easier to use.

## First example: a simple card

```html
<article class="max-w-sm rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
  <p class="text-sm font-semibold text-blue-700">Getting started</p>
  <h2 class="mt-2 text-xl font-bold text-slate-900">Build a small card</h2>
  <p class="mt-2 text-slate-600">
    Combine a few utilities to control spacing, borders, and readable text.
  </p>
  <a class="mt-4 inline-block font-medium text-blue-700 underline" href="#learn">
    Read the guide
  </a>
</article>
```

Try to read each class as a small instruction. `max-w-sm` limits the card width. `p-6` adds inner spacing. `mt-2` adds space above an element. `text-slate-600` sets a muted text color. In Tailwind v4, the default theme maps many short utility names to design tokens, and those mappings can be customized later.

## Important distinction: editor, framework, and runtime

Tailwind CSS handles styling. Vite, PostCSS, or the Tailwind CLI can process the CSS and source files. A programming language runtime (such as Node.js or Python) runs code. A browser displays the resulting page. These are separate parts of a workflow. If a button's style is missing, check whether the stylesheet loaded and whether the build process generated the class before assuming the HTML is wrong.

## Practice safely

Create a throwaway project or use the official playground while learning. Change one class at a time and observe the page. Avoid changing a production design system until you understand how its tokens and components are organized. Keep an eye on the Tailwind version: v3 and v4 differ in installation, CSS entry points, configuration, and some defaults.

## Exercises and answers

### Exercise 1
What is Tailwind CSS mainly used for?

**Answer:** It helps style HTML and component templates by composing small utility classes, then generating the corresponding CSS through its build process.

### Exercise 2
Does `text-blue-700` create a button or add interactivity?

**Answer:** No. It sets a text color. HTML creates the element, and JavaScript or a form may provide behavior.

### Exercise 3
A class appears in markup but the page looks unstyled. Name two things to check.

**Answer:** Confirm the generated stylesheet is loaded, and confirm Tailwind scans the file containing the class. Also check the build command and class spelling.

### Exercise 4
In `class="p-4 font-bold"`, what does each utility communicate?

**Answer:** `p-4` applies padding; `font-bold` applies a bold font weight.

## Challenge: style a profile card

Create a small profile card with a name, role, short description, and link. It should have internal spacing, a visible border, rounded corners, and readable contrast. Start from this structure:

```html
<article>
  <h2>Sam Rivera</h2>
  <p>Frontend learner</p>
  <p>I am practicing responsive layouts.</p>
  <a href="#portfolio">View portfolio</a>
</article>
```

**One possible solution:**

```html
<article class="max-w-md rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
  <h2 class="text-xl font-bold text-slate-900">Sam Rivera</h2>
  <p class="mt-1 font-medium text-blue-700">Frontend learner</p>
  <p class="mt-3 text-slate-600">I am practicing responsive layouts.</p>
  <a class="mt-4 inline-block rounded-md text-blue-700 underline focus-visible:outline-2 focus-visible:outline-offset-2" href="#portfolio">
    View portfolio
  </a>
</article>
```

The solution is only a starting point. Later chapters will explain each utility and show how to adapt focus styling, spacing, colors, and responsive behavior.

## Key takeaways

- Tailwind styles markup through combinations of utility classes.
- A build process scans source files and generates CSS; the browser displays it.
- HTML, CSS, JavaScript, build tools, and runtimes have different jobs.
- Learn core CSS ideas and use documentation rather than memorizing every class.
- Check the installed Tailwind version before following a setup guide.

## References

- [Tailwind CSS documentation](https://tailwindcss.com/docs)
- [Styling with utility classes](https://tailwindcss.com/docs/styling-with-utility-classes)
- [Installation overview](https://tailwindcss.com/docs/installation)
- [Compatibility](https://tailwindcss.com/docs/compatibility)