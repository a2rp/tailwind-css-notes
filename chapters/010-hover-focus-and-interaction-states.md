# Chapter 010: Hover, Focus, and Interaction States

A state variant applies a utility only when an element matches a browser state. Common examples include `hover:`, `focus:`, `focus-visible:`, `active:`, `disabled:`, `checked:`, and `invalid:`. These states let you style interactions without writing a separate selector for every case.

## Basic states

```html
<button class="rounded-md bg-blue-700 px-4 py-2 text-white hover:bg-blue-800 active:bg-blue-950">
  Save
</button>
```

The base background is blue, becomes darker while the pointer hovers, and changes again while the button is being pressed. Hover is only an enhancement; a touch screen may not have a hover action.

For keyboard users, make focus visible:

```html
<a class="rounded text-blue-700 underline focus-visible:outline-2 focus-visible:outline-offset-2" href="#details">
  Read details
</a>
```

`focus-visible:` is useful when the browser determines that visible focus styling is appropriate, commonly during keyboard navigation. Do not remove focus styles without adding a clear replacement.

## Style form states

```html
<label class="block">
  <span class="mb-1 block font-medium">Email</span>
  <input
    type="email"
    required
    class="w-full rounded-md border border-slate-300 px-3 py-2 invalid:border-rose-600 focus-visible:outline-2 focus-visible:outline-blue-700"
  >
</label>
```

The browser's validation state can activate `invalid:`. A clear label remains necessary; color alone should not be the only indication of an error. Test empty, malformed, and valid values in the browser.

A disabled control can be styled to show that it is unavailable:

```html
<button disabled class="cursor-not-allowed rounded bg-slate-300 px-4 py-2 text-slate-600">
  Not available
</button>
```

A disabled control should have an actual `disabled` attribute or application state. A class that merely looks disabled does not prevent interaction.

## Style a child based on a parent's state with `group`

Add `group` to a parent, then use a `group-*` variant on a descendant:

```html
<a href="/article" class="group block rounded-xl border p-5 hover:border-blue-500">
  <h2 class="font-semibold text-slate-900 group-hover:text-blue-700">
    Read the article
  </h2>
  <p class="mt-2 text-slate-600">The heading responds when the card is hovered.</p>
</a>
```

The heading color follows the link's hover state. Keep the actual interactive element semantically correct. If a whole card navigates, make it a link or provide a clearly labeled link rather than using a non-interactive container with click-only behavior.

## Style a sibling based on another input with `peer`

A `peer` marker lets a following sibling respond to the marked element's state:

```html
<label class="flex items-center gap-2">
  <input class="peer" type="checkbox">
  <span class="text-slate-700 peer-checked:font-semibold peer-checked:text-emerald-800">
    I agree to the terms
  </span>
</label>
```

Peer selectors typically affect following siblings, so place the peer before the element that reacts. The checkbox itself remains the actual control; do not replace it with a purely decorative span.

## Lists and structural states

Structural variants can style positions such as first, last, odd, or even children:

```html
<ul class="divide-y divide-slate-200">
  <li class="py-3 odd:bg-slate-50">First task</li>
  <li class="py-3 odd:bg-slate-50">Second task</li>
</ul>
```

The odd rows receive the subtle background. For tables, remember that row styling should preserve enough contrast and should not make data difficult to read.

## State styling checklist

- Keep a visible focus indicator for keyboard use.
- Do not use color as the only way to communicate errors or status.
- Ensure disabled styles match a real disabled state.
- Make hover a bonus, never the only way to reveal important controls.
- Check contrast in default, hover, focus, checked, error, and disabled states.

## Exercises and answers

### Exercise 1
Which variant is useful for a keyboard-visible focus indicator?

**Answer:** `focus-visible:`.

### Exercise 2
What does `group` do in the card example?

**Answer:** It marks a parent so descendants can respond to a state of that parent, such as `group-hover:`.

### Exercise 3
A button has gray text and a not-allowed cursor, but still submits the form. Why?

**Answer:** Styling alone does not disable a control. It needs a real `disabled` attribute or application logic that prevents submission.

### Exercise 4
Why should an error message not rely only on a red border?

**Answer:** Some users cannot distinguish the color, and the error may not be clear to assistive technologies. Provide text and programmatic labeling or descriptions as appropriate.

## Challenge: accessible interactive card

Create an article link that gets a stronger border on hover, keeps a visible keyboard focus ring, and changes the title color when the card is hovered.

**One possible solution:**

```html
<a href="/guides/focus" class="group block rounded-xl border border-slate-300 p-5 hover:border-indigo-600 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-700">
  <h2 class="font-semibold text-slate-900 group-hover:text-indigo-700">Keyboard focus guide</h2>
  <p class="mt-2 text-slate-600">Learn to keep interaction states visible.</p>
</a>
```

Tab to the link and verify the focus ring without using a mouse. Then hover it. Both states should be visible and the card text should remain readable.

## Key takeaways

- State variants attach styles to browser states and structural conditions.
- `group` styles descendants based on a parent; `peer` styles following siblings based on another element.
- Keyboard focus, error, and disabled states need clear accessible treatment.
- Hover is not a substitute for an accessible interaction.

## References

- [Hover, focus, and other states](https://tailwindcss.com/docs/hover-focus-and-other-states)
- [Styling with utility classes](https://tailwindcss.com/docs/styling-with-utility-classes)
- [MDN: CSS pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)