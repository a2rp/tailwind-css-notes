# Chapter 011: Dark Mode and Custom Variants

A dark theme changes surface, text, border, and sometimes image colors for a low-light appearance. Tailwind's `dark:` variant lets you define the dark styles next to the default styles. The default dark-mode behavior follows the user's operating-system color preference. A project can also configure the variant to follow a class or data attribute that its theme switcher controls.

## Add a dark style

```html
<article class="rounded-xl bg-white p-6 text-slate-900 shadow-sm dark:bg-slate-900 dark:text-slate-100">
  <h2 class="text-xl font-bold">Course notes</h2>
  <p class="mt-2 text-slate-600 dark:text-slate-300">A short description.</p>
</article>
```

Without a `dark:` prefix, the utility applies in the default theme. A prefixed utility applies when dark mode is active. Consider the whole visual system: background, text, borders, input controls, shadows, and focus rings may all need adjustments.

## Follow the user's system setting

When the default media-query behavior is used, the browser's `prefers-color-scheme` setting determines whether the dark variant matches. This is useful when a site does not provide its own theme control. Test both light and dark system settings; do not assume your development machine reflects every visitor's preference.

## Create a manual theme toggle

For a manual switch, configure the dark variant to match a class or data attribute on an ancestor. One documented class-based pattern is:

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
```

Now a `dark:` utility matches descendants of an element carrying the `.dark` class. A common arrangement places that class on the root `<html>` element. JavaScript can then toggle the class when the user activates a theme control. The control should be a real button with an accessible name, and the chosen preference can be stored if the product requires persistence.

A data-attribute pattern can be useful when the application already uses theme values such as `data-theme="dark"`:

```css
@import "tailwindcss";
@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));
```

Choose one mechanism and use it consistently. If the selector and the app's toggle do not agree, dark styles will never activate.

## Use complete dark color pairs

When changing a surface, review the content placed on it:

```html
<div class="border border-slate-200 bg-slate-50 p-5 text-slate-900 dark:border-slate-700 dark:bg-slate-800 dark:text-slate-100">
  <p class="text-slate-600 dark:text-slate-300">Readable supporting text</p>
</div>
```

A light surface with a light foreground, or a dark surface with dark text, can make content unreadable. Use browser contrast tools and check hover, focus, error, and disabled styles in both themes.

## Avoid hard-coding the theme in every component

A large app can define shared semantic theme tokens such as surface, foreground, and muted text. Components then use consistent roles rather than inventing unrelated color pairs. Chapter 012 explains theme variables. A semantic system also makes it easier to adjust the entire dark palette later.

## Prevent a theme flash

If a site remembers a user preference, ensure the theme state is applied early enough that the page does not briefly render in the wrong theme. Follow the framework's recommended initialization approach and handle cases where storage is unavailable. Do not place an untested inline script into a restrictive Content Security Policy environment.

## Exercises and answers

### Exercise 1
What does `dark:bg-slate-900` do?

**Answer:** It applies the dark slate background when Tailwind's dark variant is active.

### Exercise 2
What determines the default dark-mode state when using the default variant?

**Answer:** The browser or operating system's `prefers-color-scheme` setting.

### Exercise 3
A manually toggled `.dark` class is present on `<html>`, but `dark:` utilities do not match. What setup should you inspect?

**Answer:** Confirm the CSS declares the class-based `@custom-variant dark ...` pattern and that the class is placed on an ancestor of the styled elements.

### Exercise 4
Why should you review borders and focus states in dark mode, not just backgrounds?

**Answer:** The interface needs consistent contrast and clear interaction cues in both themes. A focus outline or border that works on a light surface may disappear on a dark one.

## Challenge: make a theme-aware notice

Create a notice with light and dark surface, text, and border colors. Make the heading stand out and retain a visible focus treatment on a link inside it.

**One possible solution:**

```html
<aside class="rounded-xl border border-blue-200 bg-blue-50 p-5 text-blue-950 dark:border-blue-800 dark:bg-slate-900 dark:text-blue-100">
  <h2 class="font-bold">New lesson</h2>
  <a class="mt-2 inline-block underline focus-visible:outline-2 focus-visible:outline-offset-2" href="#lesson">
    Open lesson
  </a>
</aside>
```

Test with both the system preference and the manual selector if your app supports it. Confirm the link remains distinguishable without depending on color alone.

## Key takeaways

- `dark:` styles content when the configured dark variant matches.
- The default behavior follows the system color preference.
- A class or data-attribute variant needs to match the theme toggle's selector.
- Review every surface and interaction state in both themes.
- Apply a saved preference early to avoid a visible flash of the wrong theme.

## References

- [Dark mode](https://tailwindcss.com/docs/dark-mode)
- [Functions and directives: custom variants](https://tailwindcss.com/docs/functions-and-directives)
- [MDN: prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme)