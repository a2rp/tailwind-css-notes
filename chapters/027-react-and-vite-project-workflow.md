# Chapter 027: React and Vite Project Workflow

Tailwind works with React by scanning JSX source for complete utility names and generating CSS. Vite connects Tailwind through its plugin, as described in Chapter 005. This chapter focuses on using classes cleanly in React components and avoiding common JSX mistakes.

## Use `className` in JSX

HTML uses `class`; React JSX uses `className`:

```jsx
export function WelcomeCard() {
  return (
    <article className="rounded-xl border border-slate-200 bg-white p-5 shadow-sm">
      <h2 className="text-xl font-bold text-slate-900">Welcome</h2>
      <p className="mt-2 text-slate-600">Your workspace is ready.</p>
    </article>
  );
}
```

This is ordinary React markup. Tailwind does not change how the component renders or handles props; it only provides generated CSS for the classes.

## Import the Tailwind stylesheet once

A typical Vite app imports its stylesheet from the root application entry:

```jsx
// src/main.jsx
import React from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import "./style.css";

createRoot(document.getElementById("root")).render(<App />);
```

The CSS file can contain:

```css
@import "tailwindcss";
```

The Tailwind Vite plugin handles processing. Keep the import in the stylesheet used by the application rather than accidentally creating a CSS file that is never imported.

## Build reusable UI components

A component can keep a repeated visual pattern in one place:

```jsx
function Button({ variant = "primary", children, ...props }) {
  const variants = {
    primary: "bg-indigo-700 text-white hover:bg-indigo-800",
    secondary: "border border-slate-300 bg-white text-slate-900 hover:bg-slate-50",
  };

  return (
    <button
      className={`rounded-lg px-4 py-2 font-semibold focus-visible:outline-2 focus-visible:outline-offset-2 ${variants[variant]}`}
      {...props}
    >
      {children}
    </button>
  );
}
```

Each class name is complete in the source, so Tailwind can detect all variants. In a production component, use a safe fallback for unknown variants and carefully decide which native button props are allowed.

## Conditional styles

Use explicit class strings for known states:

```jsx
function Notice({ kind, children }) {
  const styles = {
    success: "border-emerald-300 bg-emerald-50 text-emerald-950",
    error: "border-rose-300 bg-rose-50 text-rose-950",
  };

  const className = styles[kind] ?? "border-slate-300 bg-slate-50 text-slate-900";

  return <div className={`rounded-lg border p-4 ${className}`}>{children}</div>;
}
```

Avoid building class fragments such as `bg-${kind}-50`. Tailwind scans source statically and does not evaluate the runtime variable. The full map is clear to the compiler and to the developer.

## Keep component responsibilities clear

Use class lists for styling, props for data and behavior, and semantic elements for meaning. Do not use Tailwind classes to simulate logic. A button should still have a click handler or form behavior, and a link should still navigate. Prefer extracting a component when it is reused or has its own behavior, not just because a class list has several words.

## Debug missing React utilities

- Check that the `.jsx` or `.tsx` file is included in source detection.
- Confirm the Tailwind Vite plugin and CSS import are active.
- Search for the complete class in source; avoid dynamic fragments.
- Check that the dev server reports no build error.
- Inspect the browser's generated and computed styles.

## Exercises and answers

### Exercise 1
What attribute does JSX use for CSS classes?

**Answer:** `className`.

### Exercise 2
Why should React conditional classes use a map of full strings?

**Answer:** Tailwind scans source text and cannot evaluate runtime string construction. Complete class strings can be detected and generated.

### Exercise 3
Where should the CSS entry be imported in a typical Vite React app?

**Answer:** It is commonly imported from the application's root JavaScript or TypeScript entry file, such as `src/main.jsx`.

### Exercise 4
What should a reusable Button component own besides its class list?

**Answer:** Appropriate button semantics and behavior, with props handled safely and an accessible focus state.

## Challenge: build a status component

Create a reusable React status card with success and warning variants, a default fallback, and a title plus message.

**One possible solution:**

```jsx
function StatusCard({ kind = "success", title, children }) {
  const styles = {
    success: "border-emerald-300 bg-emerald-50 text-emerald-950",
    warning: "border-amber-300 bg-amber-50 text-amber-950",
  };
  const variant = styles[kind] ?? "border-slate-300 bg-slate-50 text-slate-900";

  return (
    <section className={`rounded-xl border p-5 ${variant}`}>
      <h2 className="font-bold">{title}</h2>
      <p className="mt-2">{children}</p>
    </section>
  );
}
```

Render both variants and an unknown kind to test the fallback. If the message is an urgent live update, add the appropriate live-region behavior based on the application requirement; do not add ARIA roles by default.

## Key takeaways

- Use `className` in JSX and import the Tailwind stylesheet in the app entry.
- Keep complete class strings in source for reliable detection.
- Extract repeated behavior and visual patterns into understandable components.
- Keep semantics and interaction logic in React/HTML rather than styling alone.
- Debug the Vite plugin, stylesheet import, source scan, and browser output in order.

## References

- [Install Tailwind with Vite](https://tailwindcss.com/docs/installation/using-vite)
- [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Styling with utility classes](https://tailwindcss.com/docs/styling-with-utility-classes)
- [React: describing the UI](https://react.dev/learn/describing-the-ui)