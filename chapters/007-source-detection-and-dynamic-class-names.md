# Chapter 007: Source Detection and Dynamic Class Names

Tailwind generates CSS for utility classes it finds in your source files. If a class is visible in the browser markup but has no generated rule, source detection is one of the first things to check.

## How automatic detection works

Tailwind scans source files as plain text. It looks for tokens that could be utility names, then generates CSS for valid candidates. It does not run your JavaScript, evaluate a component, or know the final value of an expression. This keeps the process fast and framework-independent, but it means class names need to appear as complete strings somewhere Tailwind scans.

For example, this is easy to detect:

```html
<div class="rounded-lg bg-sky-700 p-4 text-white">Welcome</div>
```

The tokens `rounded-lg`, `bg-sky-700`, `p-4`, and `text-white` are complete strings in the file.

## Avoid composing fragments

A common mistake is constructing part of a utility dynamically:

```jsx
// Avoid this pattern
<div className={`bg-${tone}-700 text-white`}>Status</div>
```

At runtime, `tone` might be `sky` or `rose`, but Tailwind's scanner does not execute that expression. It sees fragments rather than the final complete class names. Use a lookup table with full names:

```jsx
const toneClasses = {
  success: "bg-emerald-700 text-white",
  warning: "bg-amber-200 text-amber-950",
  danger: "bg-rose-700 text-white",
};

function Status({ tone, children }) {
  return (
    <span className={`rounded px-3 py-1 ${toneClasses[tone]}`}>
      {children}
    </span>
  );
}
```

The fixed shared classes and every full option are present as literal strings. If an unexpected `tone` arrives, add a safe default in the application logic rather than generating an arbitrary class name.

## Where scanning starts

In a simple project, Tailwind generally starts detecting files from the current working directory and follows its source scanning rules. Files excluded by version-control ignore rules, dependencies such as `node_modules`, and files outside the project may not be included by default. A monorepo, a shared component package, or a build command run from a different directory can therefore require explicit source configuration.

Tailwind v4 provides CSS directives to customize source scanning. For example, a project can register an additional path with `@source`:

```css
@import "tailwindcss";
@source "../packages/ui/src";
```

Paths are interpreted relative to the stylesheet containing the directive. Confirm the exact path from that stylesheet, not from your terminal's current folder. The official source-detection docs also describe how to control the base path and how to explicitly include candidates when needed.

## Debug source detection step by step

1. Confirm the class is spelled correctly and is a valid utility.
2. Search the project for the complete class string.
3. Check whether the source file is ignored or outside Tailwind's detected paths.
4. Check whether the CSS file includes Tailwind and whether the build ran.
5. Add a precise source path or candidate only when needed.
6. Rebuild and inspect the generated CSS or browser computed styles.

Do not add a broad safelist as the first fix. If the path is wrong, registering the real source directory is usually clearer and keeps the setup maintainable.

## Example: class from a shared package

Suppose an app lives in `apps/shop` and imports components from `packages/ui`. If the active CSS file is `apps/shop/src/app.css`, the component files may not be in the default scan paths. Register them relative to that CSS file:

```css
@import "tailwindcss";
@source "../../../packages/ui/src";
```

The number of `../` segments depends on the real folder structure. Verify it by resolving the path from `app.css` to the package directory. A wrong relative path silently leaves those utilities out of the generated output.

## Exercises and answers

### Exercise 1
Does Tailwind execute JavaScript expressions to find the final runtime class string?

**Answer:** No. It scans source text for complete class candidates; it does not evaluate the application's code.

### Exercise 2
Why can `text-${size}` fail?

**Answer:** Complete names such as `text-sm` and `text-lg` may not appear in the scanned source, so Tailwind cannot know which CSS to generate. Use a map with full class strings.

### Exercise 3
A class works in `src/App.jsx` but not in a shared package component. What is a likely cause?

**Answer:** The shared package's source directory may not be detected. Add the correct source path using the documented `@source` mechanism or configure the scan base appropriately.

### Exercise 4
Where is a relative `@source` path resolved from?

**Answer:** From the stylesheet containing the `@source` directive.

## Challenge: implement explicit status classes

Create a JavaScript mapping for `success`, `pending`, and `failed` statuses. Each entry must use complete background and text utility names. Render the chosen entry on a badge.

**One possible solution:**

```jsx
const statusStyles = {
  success: "bg-emerald-100 text-emerald-900",
  pending: "bg-amber-100 text-amber-950",
  failed: "bg-rose-100 text-rose-900",
};

function Badge({ status, children }) {
  const styles = statusStyles[status] ?? "bg-slate-100 text-slate-900";
  return <span className={`rounded-full px-3 py-1 text-sm font-medium ${styles}`}>{children}</span>;
}
```

All possible utility strings are complete in the source. The fallback prevents an unknown status from rendering without a defined style.

## Key takeaways

- Tailwind scans source text; it does not evaluate runtime expressions.
- Store complete utility names in conditional maps instead of concatenating fragments.
- Shared packages and monorepos may need explicit source registration.
- Resolve `@source` paths from the stylesheet that declares them.
- Diagnose scanning before adding safelist entries.

## References

- [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives)
- [Upgrade guide: source detection changes](https://tailwindcss.com/docs/upgrade-guide)