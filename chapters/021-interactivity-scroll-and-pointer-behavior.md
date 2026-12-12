# Chapter 021: Interactivity, Scroll, and Pointer Behavior

Interactivity utilities affect how users point, select, scroll, and manipulate elements. These classes modify browser behavior, so apply them only when the interface has a clear interaction design.

## Cursor and pointer events

Utilities such as `cursor-pointer`, `cursor-not-allowed`, `pointer-events-none`, and `pointer-events-auto` control cursor feedback or whether an element participates in pointer hit testing.

```html
<button class="cursor-pointer rounded bg-indigo-700 px-4 py-2 text-white">Open</button>
```

A pointer cursor is not a substitute for using a real button or link. Likewise, `pointer-events-none` does not disable keyboard focus or application behavior. Use a real `disabled` state for controls that cannot be activated.

## Text selection and resizing

The `select-none` utility prevents text selection; use it sparingly because it can interfere with copying. It may make sense for a purely decorative control surface, but not for paragraph text or values users may need to copy.

The `resize` utility lets users resize a textarea or another resizable element:

```html
<textarea class="min-h-28 w-full resize-y rounded-md border border-slate-300 p-3" aria-label="Notes"></textarea>
```

`resize-y` allows vertical resizing while preserving the width. Do not remove resizing from a text input without a good reason; users with larger text or assistive workflows may benefit from it.

## Smooth scrolling

A `scroll-smooth` utility can animate in-page navigation when a link targets a section:

```html
<a href="#faq">Skip to frequently asked questions</a>

<section id="faq" class="scroll-mt-20">
  <h2>Frequently asked questions</h2>
</section>
```

The target's scroll margin can leave room below a sticky header. Respect reduced-motion preferences when adding smooth behavior, since animated scrolling can be uncomfortable for some users.

## Scroll snapping

Scroll snapping can help a horizontal gallery settle on items, but it should not trap users or make scrolling unpredictable:

```html
<div class="flex snap-x snap-mandatory gap-4 overflow-x-auto">
  <article class="w-72 shrink-0 snap-start rounded-lg border p-4">Slide one</article>
  <article class="w-72 shrink-0 snap-start rounded-lg border p-4">Slide two</article>
  <article class="w-72 shrink-0 snap-start rounded-lg border p-4">Slide three</article>
</div>
```

The container enables horizontal snapping; each child marks a snap point. Test with touch, mouse wheel, keyboard, and reduced-motion settings. Avoid mandatory snapping for long-form content where it can make arbitrary positions difficult to reach.

## Touch action

Touch-action utilities limit which touch gestures the browser handles on an element. These are specialized; incorrect settings can prevent pinch zoom or normal page scrolling. Do not disable browser gestures without a strong product requirement and thorough device testing.

## Form controls and accent colors

Utilities can style focus, placeholder text, caret color, and the accent color of native checkboxes or radio buttons:

```html
<label class="flex items-center gap-2">
  <input type="checkbox" class="size-4 accent-indigo-700">
  <span>Remember this device</span>
</label>
```

Keep native controls usable and clearly labeled. A visual style should not make the checkbox's checked state ambiguous.

## Exercises and answers

### Exercise 1
Does `pointer-events-none` make an element inaccessible to keyboard users?

**Answer:** No. It changes pointer hit testing; it does not by itself remove keyboard focusability or application behavior.

### Exercise 2
Why should `select-none` not be used on ordinary paragraph text?

**Answer:** It can prevent users from selecting and copying text, which is often an important browser capability.

### Exercise 3
What does `snap-x` do in the gallery example?

**Answer:** It enables horizontal scroll snapping behavior on the container. Child snap utilities define where scrolling can settle.

### Exercise 4
What could `scroll-mt-20` help with?

**Answer:** It adds scroll margin above a section target so anchored navigation can leave space beneath a sticky header.

## Challenge: a keyboard-usable horizontal gallery

Create a horizontally scrollable row of cards with snap points and focusable links inside each card. Keep each card a fixed width so the gallery can scroll.

**One possible solution:**

```html
<div class="flex snap-x snap-proximity gap-4 overflow-x-auto scroll-smooth p-2">
  <article class="w-72 shrink-0 snap-start rounded-xl border p-4">
    <h2 class="font-bold">Starter kit</h2>
    <a class="mt-3 inline-block underline focus-visible:outline-2" href="/kits/starter">View kit</a>
  </article>
  <article class="w-72 shrink-0 snap-start rounded-xl border p-4">
    <h2 class="font-bold">Pro kit</h2>
    <a class="mt-3 inline-block underline focus-visible:outline-2" href="/kits/pro">View kit</a>
  </article>
</div>
```

Test whether users can scroll past each card and reach the links with the keyboard. If the motion feels forced or the content is hard to reach, use less strict snapping or remove it.

## Key takeaways

- Pointer, keyboard, touch, and selection behaviors are separate concerns.
- Use semantic controls and real disabled states, not cursor styling alone.
- Preserve text selection and browser gestures unless there is a clear reason to change them.
- Scroll snapping is best for discrete collections, not long continuous text.
- Test scrolling with mouse, touch, keyboard, and reduced-motion preferences.

## References

- [Pointer events](https://tailwindcss.com/docs/pointer-events)
- [User select](https://tailwindcss.com/docs/user-select)
- [Scroll behavior](https://tailwindcss.com/docs/scroll-behavior)
- [Scroll snap type](https://tailwindcss.com/docs/scroll-snap-type)
- [Resize](https://tailwindcss.com/docs/resize)