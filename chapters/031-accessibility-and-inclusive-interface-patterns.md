# Chapter 031: Accessibility and Inclusive Interface Patterns

Accessibility means people with different abilities, devices, and input methods can use the interface. Tailwind can style accessible states, but it cannot make an incorrect HTML structure accessible by itself. Start with semantic markup and use utilities to make the visual experience clear.

## Use the right HTML element

Use headings for document structure, links for navigation, buttons for actions, and labels for form controls. A styled `<div>` does not gain keyboard behavior or semantics automatically.

```html
<label class="block">
  <span class="mb-1 block font-medium text-slate-900">Email address</span>
  <input type="email" autocomplete="email" class="w-full rounded border px-3 py-2">
</label>
```

The label gives the input an accessible name. Placeholder text is not a replacement for a label because it disappears when the user types and may have poor contrast.

## Preserve keyboard focus

Every interactive element needs a visible focus indicator. Use a clear `focus-visible:` treatment and test by pressing Tab and Shift+Tab:

```html
<a class="rounded text-indigo-700 underline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-indigo-700" href="/help">
  Get help
</a>
```

Do not remove outlines unless you replace them with an equally visible style. Test against the actual surface colors in both light and dark themes.

## Contrast and non-color cues

Text, icons, borders, and controls need sufficient contrast. Do not rely on color alone to show errors, success, or selection. Pair color with a status word, icon with an accessible label, or shape/pattern where appropriate. Check small text and disabled controls separately; they can be difficult to see.

## Respect motion preferences

Use `motion-reduce:` to disable nonessential transitions or transforms. Preserve the meaning of the interaction with a non-motion cue such as a color or border change. Avoid automatic, looping animation unless it provides necessary information and can be paused or reduced.

## Make hidden content intentional

`hidden` removes content from layout and normally from accessibility APIs. `invisible` keeps layout space but hides visual rendering. `sr-only` visually hides text while keeping it available to screen readers. Choose based on purpose and test with assistive technology; do not use these utilities interchangeably.

```html
<button class="rounded p-2 focus-visible:outline-2" aria-label="Close dialog">
  <svg aria-hidden="true" class="size-5">...</svg>
</button>
```

An icon-only control needs an accessible name. If the icon is decorative and a visible label already names the control, hiding the SVG from assistive technology avoids duplicate announcements.

## Support zoom, reflow, and touch

Test at increased browser zoom and narrow widths. Avoid fixed heights that clip text. Give controls adequate target size and spacing. Do not disable pinch zoom or browser gestures without a compelling and tested requirement. Ensure content can reflow without horizontal scrolling except for inherently two-dimensional content such as wide data tables.

## Forms and error messaging

Errors should identify which field has a problem and explain how to fix it. Use text and programmatic relationships when the framework supports them. A red outline can reinforce the error, but should not be the only message. Keep keyboard focus and screen-reader announcements in mind when errors update dynamically.

## Exercises and answers

### Exercise 1
Does a visible label replace the need for semantic form markup?

**Answer:** No. Use a real `<label>` associated with the input or a correctly nested label, along with the appropriate input type.

### Exercise 2
What should you do if you remove the browser's default focus outline?

**Answer:** Provide an equally visible custom focus indicator and test it with keyboard navigation on every relevant surface.

### Exercise 3
Why should an error not be communicated by a red border alone?

**Answer:** Color may not be perceived, and the cause and correction are not explained. Provide text and a suitable programmatic association.

### Exercise 4
Which utility can visually hide text while keeping it available to screen readers?

**Answer:** `sr-only`, used only when visually hidden text is appropriate for the design.

## Challenge: accessible form field

Create an email field with a visible label, helper text, error message, and clear focus styling. Keep the instruction understandable without color.

**One possible solution:**

```html
<div>
  <label for="email" class="mb-1 block font-medium text-slate-900">Email address</label>
  <p id="email-help" class="mb-2 text-sm text-slate-600">Use the address connected to your account.</p>
  <input id="email" name="email" type="email" aria-describedby="email-help email-error" aria-invalid="true" class="w-full rounded-md border border-rose-700 px-3 py-2 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-700">
  <p id="email-error" class="mt-2 text-sm font-medium text-rose-800">Enter a valid email address.</p>
</div>
```

Use `aria-invalid="true"` only while the field is actually invalid, and ensure the framework updates the described message correctly. Test the field by keyboard and with a screen reader.

## Key takeaways

- Semantic HTML and accessible behavior come before visual utilities.
- Keep focus visible and test keyboard interaction.
- Pair color with text or another cue for status and error meaning.
- Respect reduced-motion, zoom, and reflow preferences.
- Use `hidden`, `invisible`, and `sr-only` for different purposes.

## References

- [Tailwind hover, focus, and other states](https://tailwindcss.com/docs/hover-focus-and-other-states)
- [Tailwind accessibility utilities](https://tailwindcss.com/docs/forced-color-adjust)
- [W3C Web Accessibility Initiative](https://www.w3.org/WAI/fundamentals/)
- [MDN: form labels](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label)