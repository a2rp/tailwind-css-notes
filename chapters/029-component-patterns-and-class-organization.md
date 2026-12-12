# Chapter 029: Component Patterns and Class Organization

Tailwind classes often sit directly on the markup they style. That makes one-off styling easy to locate. When the same visual pattern appears repeatedly, a reusable component can centralize the structure, behavior, and style choices.

## Start with semantic components

A button is more than a visual shape. A shared button component can ensure consistent padding, focus behavior, disabled handling, and button semantics:

```jsx
function Button({ variant = "primary", children, ...props }) {
  const variants = {
    primary: "bg-indigo-700 text-white hover:bg-indigo-800",
    secondary: "border border-slate-300 bg-white text-slate-900 hover:bg-slate-50",
  };

  const variantClasses = variants[variant] ?? variants.primary;

  return (
    <button
      className={`inline-flex items-center justify-center rounded-lg px-4 py-2 font-semibold focus-visible:outline-2 focus-visible:outline-offset-2 ${variantClasses}`}
      {...props}
    >
      {children}
    </button>
  );
}
```

The classes are kept in a small map with complete strings. The fallback ensures an unexpected variant does not remove core styling. The component remains a real button and accepts native button properties.

## Decide when to extract a pattern

Extract a pattern when it is repeated, has a meaningful name, or has its own behavior. Keep a one-off element inline when extracting it would only create an extra file or indirection. The best abstraction is the one that makes later changes safer and easier to find.

Useful candidates include:

- Button and link treatments used throughout the app.
- Form controls with consistent error and focus behavior.
- Cards with a shared header/body/footer structure.
- Badges whose visual state depends on a known set of values.

## Keep variant maps explicit

A class composition helper can make conditional styles easier to read, but still provide complete utility strings:

```jsx
const badgeClasses = {
  active: "bg-emerald-100 text-emerald-900",
  paused: "bg-amber-100 text-amber-950",
  archived: "bg-slate-100 text-slate-700",
};
```

Use a default or validate the variant. Avoid interpolating a color word into a class name. If you introduce a helper package, check whether it is maintained and whether it solves a real project need.

## Organize long class lists

A team can agree on a consistent order such as layout, sizing, spacing, typography, color, border/effects, then states. This is a readability convention, not a CSS precedence rule. Class order in the HTML string does not reliably determine which conflicting utility wins.

If two classes set the same property, remove the unintended one or use the project's documented conflict-resolution tool. Do not assume `p-8` overrides `p-4` merely because it appears later in the attribute. Inspect the generated CSS or computed styles.

## Avoid accidental abstraction and duplication

Repeated class strings in unrelated components may represent a genuine design pattern or may only look similar. Compare behavior and semantics before extracting. A shared component should allow meaningful variations without turning into a large collection of unrelated boolean props.

For example, if a card's border, background, padding, and interaction are identical across pages, a `Card` component can help. If two surfaces only share `rounded-lg`, sharing a component may be unnecessary.

## Exercises and answers

### Exercise 1
When is a reusable component a good choice for Tailwind styles?

**Answer:** When the visual pattern is repeated, has meaningful behavior or semantics, or needs to be maintained consistently in one place.

### Exercise 2
Does ordering `p-4 p-8` in the class string guarantee the latter wins?

**Answer:** No. The HTML token order is not a reliable CSS precedence rule. Avoid conflicting utilities and inspect the actual generated cascade.

### Exercise 3
Why use complete class strings in a variant map?

**Answer:** Tailwind can detect complete class candidates, and developers can inspect each visual variant clearly.

### Exercise 4
Should two elements become one shared component just because both use `rounded-lg`?

**Answer:** Not necessarily. Share a component when structure, behavior, and maintenance needs are meaningfully common, not for one incidental class.

## Challenge: design a reusable alert component

Create a React alert with `info` and `success` variants, a title, a message, and a safe fallback. Keep the class names complete.

**One possible solution:**

```jsx
function Alert({ kind = "info", title, children }) {
  const variants = {
    info: "border-sky-300 bg-sky-50 text-sky-950",
    success: "border-emerald-300 bg-emerald-50 text-emerald-950",
  };
  const styles = variants[kind] ?? variants.info;

  return (
    <section className={`rounded-lg border p-4 ${styles}`}>
      <h2 className="font-bold">{title}</h2>
      <p className="mt-1">{children}</p>
    </section>
  );
}
```

If the alert announces an asynchronous update, decide whether it should use a live region and at what urgency. Static informational blocks should not automatically be given alert semantics.

## Key takeaways

- Direct utility classes are clear for one-off markup.
- Extract reusable components for meaningful repeated structure and behavior.
- Variant maps should contain full utility names and provide a safe fallback.
- Class ordering is a readability convention, not conflict precedence.
- Avoid abstractions based on a single shared decorative utility.

## References

- [Styling with utility classes](https://tailwindcss.com/docs/styling-with-utility-classes)
- [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles)
- [React: passing props to a component](https://react.dev/learn/passing-props-to-a-component)