# Chapter 008: Utility Classes, Arbitrary Values, and Variants

Tailwind class names combine a readable utility with optional values and conditions. Learning the pattern helps you explore the framework without memorizing every single class.

## Read a utility as a CSS idea

Many utility names describe the CSS property they affect:

```html
<div class="p-4 text-lg font-semibold text-slate-800"></div>
```

- `p-4` means padding from the spacing scale.
- `text-lg` selects a font size.
- `font-semibold` selects a font weight.
- `text-slate-800` selects a theme color.

Some names are abbreviated because they are common: `px-4` is horizontal padding, `mt-3` is top margin, `w-full` is full width, and `rounded-md` is a medium radius. If a name is unfamiliar, search the official documentation by CSS property.

## Add conditions with variants

A variant prefixes a utility with a condition. Use `hover:` to style a hovered element, `focus-visible:` for keyboard-visible focus, and a responsive prefix such as `md:` to change a style at a breakpoint:

```html
<button class="bg-indigo-700 px-4 py-2 text-white hover:bg-indigo-800 focus-visible:outline-2 focus-visible:outline-offset-2">
  Continue
</button>
```

Each prefix applies only under its condition. Multiple variants can be combined when the intent is clear:

```html
<div class="hidden md:block">Visible from the medium breakpoint upward</div>
```

The underlying CSS rules and conditions still decide how styles apply. Do not assume that the order of class words in an HTML attribute is a reliable way to resolve two conflicting utilities; avoid contradictory utilities and inspect computed CSS when conflicts arise.

## Use arbitrary values sparingly

The theme supplies a useful set of standard values. If a design truly needs an exact value outside that scale, an arbitrary value can express it in square brackets:

```html
<div class="w-[37rem] bg-[#316ff6] p-[18px]">Custom dimensions</div>
```

An arbitrary property can represent a CSS declaration that does not have a named utility:

```html
<div class="[mask-type:luminance]">Custom CSS property</div>
```

Arbitrary values are useful for one-off precision, but repeated magic numbers make a design system harder to tune. If a value is shared or has design meaning, define a theme token and use the resulting utility instead.

## Understand underscores in values

A space cannot always be written literally inside a class token. Tailwind uses underscores in certain arbitrary values to represent spaces, such as a font stack or a background image expression. For example:

```html
<p class="font-[Arial,sans-serif]">A custom font stack</p>
<div class="bg-[url('/images/cover-photo.jpg')] bg-cover bg-center"></div>
```

When in doubt, use the official arbitrary-value syntax for the specific CSS property. Some values have special parsing rules, especially strings and `var(...)` expressions.

## Build readable class lists

A long class list is easier to scan when you group related concerns: layout, spacing, typography, color, and interaction. Consistency matters more than a single mandatory order. For example:

```html
<article class="flex flex-col gap-3 rounded-xl border border-slate-200 bg-white p-5 shadow-sm hover:shadow-md">
  <h2 class="text-xl font-bold text-slate-900">Weekly report</h2>
  <p class="text-slate-600">A quick summary of project activity.</p>
</article>
```

If the list becomes difficult to understand or repeats across many pages, move the pattern into a framework component or a well-scoped custom style. Avoid adding both `p-4` and `p-8` to the same element and expecting the HTML word order to select the desired one.

## Examples: same content, different conditions

```html
<p class="text-sm md:text-base lg:text-lg">
  Text grows at wider viewport sizes.
</p>

<a class="text-slate-700 hover:text-indigo-700 focus-visible:underline" href="#guide">
  Read the guide
</a>
```

The first paragraph changes font size at responsive breakpoints. The link changes color on hover and gains an underline when it receives visible keyboard focus.

## Exercises and answers

### Exercise 1
What does `px-6` usually control?

**Answer:** Left and right padding, using a value from the spacing scale.

### Exercise 2
In `hover:bg-slate-900`, what does the prefix mean?

**Answer:** Apply the background-color utility while the element matches the hover state.

### Exercise 3
When is `w-[37rem]` reasonable, and when should you prefer a theme token?

**Answer:** It is reasonable for a one-off exact value. If the same width is used repeatedly or belongs to a design scale, define a shared theme value instead.

### Exercise 4
Why should you avoid `p-4 p-8` on one element?

**Answer:** The utilities conflict on the same CSS property. The final winner depends on generated CSS order, not a safe “last word wins” rule. Keep one intended padding utility.

## Challenge: style a responsive call-to-action

Create a button that is full width on a small screen, becomes content-sized from the medium breakpoint, has comfortable padding, and has visible hover and keyboard-focus styles.

**One possible solution:**

```html
<button class="w-full rounded-lg bg-indigo-700 px-5 py-3 font-semibold text-white hover:bg-indigo-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-700 md:w-auto">
  Start learning
</button>
```

`w-full` is the base style, while `md:w-auto` overrides its width at the medium breakpoint and above. Hover and focus-visible styles are separate state conditions. Confirm the breakpoint behavior in a browser by resizing the viewport.

## Key takeaways

- Most utilities map directly to familiar CSS properties.
- Variants such as `hover:` and `md:` add a state or viewport condition.
- Arbitrary values are useful for rare exact values; repeated values belong in theme tokens.
- Conflicting utilities should be removed or resolved intentionally, not ordered by guesswork.
- Keep class lists consistent and extract repeated patterns when helpful.

## References

- [Styling with utility classes](https://tailwindcss.com/docs/styling-with-utility-classes)
- [Hover, focus, and other states](https://tailwindcss.com/docs/hover-focus-and-other-states)
- [Responsive design](https://tailwindcss.com/docs/responsive-design)
- [Theme variables](https://tailwindcss.com/docs/theme)