# Chapter 020: Transforms, Transitions, and Animation

Transforms change an element's visual position, scale, rotation, or skew. Transitions animate a change between values. Keyframe animations describe a sequence that can repeat or play without a direct user interaction. Use motion to clarify state, not to distract.

## Add a subtle transition

```html
<button class="rounded-lg bg-indigo-700 px-4 py-2 text-white transition-colors duration-200 hover:bg-indigo-800">
  Save
</button>
```

`transition-colors` selects color-related properties to animate, and `duration-200` sets a short duration. A transition does not create a hover state; it smooths the change between the base and hover styles.

Avoid using a broad `transition-all` everywhere. It can animate properties you did not intend and make it harder to understand performance. Choose a transition utility that matches the state change, such as colors, opacity, or transform.

## Transform an element

```html
<a class="inline-block transition-transform duration-200 hover:-translate-y-0.5" href="/details">
  View details
</a>
```

The link moves slightly upward on hover. Transforms affect visual rendering and can create a stacking context; they do not change the normal flow position of surrounding content. Keep movement small so it does not cause disorientation.

Other common transform effects include scaling, rotating, and translating. A tiny scale change can work for an icon or card, but a large scale may overlap neighbors or shift focus visually.

## Use built-in animation utilities

Tailwind includes a few simple animation utilities such as `animate-spin`, `animate-ping`, `animate-pulse`, and `animate-bounce`. They are useful for a small loading indicator or status cue:

```html
<span class="inline-block size-3 animate-pulse rounded-full bg-emerald-600" aria-hidden="true"></span>
<span class="sr-only">Saving</span>
```

A decorative animation should not be the only signal that an operation is happening. Provide readable status text and use live-region behavior if the update must be announced. Stop or reduce motion when it is not necessary.

## Respect reduced-motion preferences

Some people enable reduced motion in their operating system because animation can cause discomfort. Use `motion-reduce:` to disable or simplify nonessential movement, or `motion-safe:` to apply motion only when the user has not requested reduced motion:

```html
<div class="transition-transform duration-300 motion-reduce:transform-none motion-reduce:transition-none hover:-translate-y-1">
  Card content
</div>
```

Check the browser's emulated reduced-motion setting. A reduced-motion alternative should preserve the meaning of the interaction, such as a color or border change rather than a moving effect.

## Define a small custom animation

In Tailwind v4, theme variables can define an animation utility and keyframes:

```css
@import "tailwindcss";

@theme {
  --animate-wiggle: wiggle 1s ease-in-out infinite;

  @keyframes wiggle {
    0%, 100% { transform: rotate(-3deg); }
    50% { transform: rotate(3deg); }
  }
}
```

Then use `animate-wiggle` in markup. Use a custom animation only when a built-in effect does not fit. Make sure infinite motion has a purpose and can be paused or reduced when appropriate.

## Exercises and answers

### Exercise 1
What does a transition do, and what does it not do by itself?

**Answer:** It animates a property change between states. It does not create the state change; a hover, focus, class update, or other rule must change the property.

### Exercise 2
Which variant should you consider for users who request less movement?

**Answer:** `motion-reduce:` can disable or simplify a nonessential animation. `motion-safe:` can apply motion only when reduced motion is not requested.

### Exercise 3
Why can a large transform scale cause problems?

**Answer:** It may overlap nearby content or make motion uncomfortable, even though it does not change the element's normal layout space.

### Exercise 4
Why should a loading animation have text or another status cue?

**Answer:** The animation alone may not communicate its meaning to all users, and some people may not see or perceive it.

## Challenge: a reduced-motion-aware card

Make a card lift slightly on hover with a brief transform transition, but remove motion for users who request reduced motion. Keep a non-motion hover cue.

**One possible solution:**

```html
<a href="/course" class="block rounded-xl border border-slate-200 p-5 transition-transform duration-200 hover:-translate-y-1 hover:border-indigo-500 motion-reduce:transform-none motion-reduce:transition-none">
  <h2 class="font-bold text-slate-900">Tailwind foundations</h2>
  <p class="mt-2 text-slate-600">Start with utilities and responsive layouts.</p>
</a>
```

The border change remains when transform movement is removed. Test with reduced motion enabled and disabled, using both keyboard focus and pointer hover.

## Key takeaways

- Transitions smooth a state change; they do not create one.
- Prefer a targeted transition such as `transition-colors` or `transition-transform`.
- Transforms affect visual position but do not move surrounding layout.
- Use `motion-reduce:` or `motion-safe:` for motion preferences.
- Keep animation purposeful, modest, and accompanied by an understandable status.

## References

- [Transition property](https://tailwindcss.com/docs/transition-property)
- [Transition duration](https://tailwindcss.com/docs/transition-duration)
- [Transform](https://tailwindcss.com/docs/transform)
- [Animation](https://tailwindcss.com/docs/animation)
- [Motion preferences](https://tailwindcss.com/docs/hover-focus-and-other-states#prefers-reduced-motion)