# Chapter 002: HTML, CSS, and Browser Foundations

Tailwind is easier to learn when you can recognize the HTML elements it styles and the CSS ideas its utilities represent. You do not need to become a CSS expert first, but you should know the roles of markup, styles, and the browser.

## HTML describes meaning and structure

HTML creates the document's elements. Tags such as `<h1>`, `<p>`, `<button>`, and `<a>` say what the content is. Attributes provide additional information: `href` tells a link where to go, `type` describes a button, and `class` provides a place to attach styles.

```html
<main>
  <article>
    <h1>Trail shoes</h1>
    <p>Lightweight shoes for weekend hikes.</p>
    <a href="/products/trail-shoes">View product</a>
  </article>
</main>
```

Prefer elements that express their purpose. A real `<button>` supports keyboard activation and button behavior; a `<div>` does not become a button merely because it looks clickable. Tailwind changes appearance, not semantic meaning.

## CSS changes appearance

CSS rules select elements and assign property values. A declaration has a property and value:

```css
.card {
  padding: 1.5rem;
  color: #1e293b;
  border-radius: 0.75rem;
}
```

The selector `.card` targets elements whose class contains `card`. `padding`, `color`, and `border-radius` are CSS properties. Tailwind utility classes are generated CSS rules with predictable selectors. For example, `p-6` represents padding from the spacing scale, and `rounded-xl` represents a border radius token.

## The box model

A normal element is a box. Its content is surrounded by padding, border, and margin:

- **Content:** text, image, or child elements.
- **Padding:** space inside the border.
- **Border:** visible edge around the padded box.
- **Margin:** space outside the border.

```html
<div class="m-4 border-2 p-4">Content inside the box</div>
```

Here `p-4` creates inner spacing, `border-2` gives the box a thicker edge, and `m-4` adds outer spacing. A page that feels cramped usually needs padding or margin in the right place. Use browser developer tools to inspect the actual box instead of guessing.

## The cascade and conflicting styles

When multiple CSS rules match an element, the browser resolves them using cascade rules such as origin, importance, layers, specificity, and source order. Tailwind utilities are still CSS, so ordinary CSS rules can override them. If a class appears ineffective, the issue may be a conflicting selector, a more specific rule, a missing generated class, or a stylesheet that was not loaded.

For example, a custom rule like `.notice p { color: red; }` may affect a paragraph even if the paragraph also has a Tailwind text-color class. Inspect the computed styles panel to see which declaration wins.

## Responsive browser basics

A responsive page adapts to different viewport widths. The viewport is the visible browser area. On a narrow phone, a two-column layout may be too crowded; on a wide screen, a single narrow column may waste space. Tailwind's responsive variants let you apply a utility at a breakpoint, but you still need to think about the actual content and test different widths.

For pages designed for mobile screens, include a viewport declaration in the document head:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Use the browser's responsive design mode or resize the window to test a layout instead of assuming it works from a desktop screenshot.

## Browser developer tools

Developer tools are built into modern browsers. The Elements or Inspector panel shows the DOM and lets you select an element. The Styles panel lists matched rules, while the Computed panel reports final values. The console can report JavaScript errors; the Network panel can show missing stylesheet requests. Useful questions include:

1. Is the expected element in the DOM?
2. Is the compiled Tailwind stylesheet loaded?
3. Did the utility rule get generated?
4. Is another rule overriding it?
5. Is the element's parent controlling layout or width?

## Small example: inspect a styled heading

```html
<h1 class="mb-4 text-3xl font-bold text-slate-900">Welcome</h1>
```

This is still a heading in HTML. Tailwind classes add bottom margin, font size, weight, and text color. If the text is not large, inspect the computed `font-size` value. If no matching rule appears, check the build and file detection. If the rule appears crossed out, another declaration is taking precedence.

## Exercises and answers

### Exercise 1
What is the difference between HTML and CSS?

**Answer:** HTML defines document structure and meaning. CSS controls presentation, such as color, spacing, typography, and layout.

### Exercise 2
In `class="mt-4 p-4"`, which utility affects space outside the element and which affects space inside it?

**Answer:** `mt-4` adds top margin outside the element. `p-4` adds padding inside the border.

### Exercise 3
A Tailwind class is present in the HTML, but the Styles panel shows no matching rule. What should you check first?

**Answer:** Check that the Tailwind stylesheet is loaded, that the build process ran successfully, and that Tailwind scans the file containing the class.

### Exercise 4
Why should a clickable action usually use `<button>` or `<a>` instead of a styled `<div>`?

**Answer:** Buttons and links have built-in semantics, keyboard behavior, and accessibility expectations. A styled div has none of those automatically.

## Challenge: diagnose a crowded card

Given this markup, identify a way to create breathing room and make the link look distinct:

```html
<article class="border">
  <h2>Weekend workshop</h2>
  <p>Learn to build a responsive page.</p>
  <a href="/workshop">Details</a>
</article>
```

**One possible solution:**

```html
<article class="max-w-md rounded-lg border border-slate-300 p-6">
  <h2 class="text-xl font-bold text-slate-900">Weekend workshop</h2>
  <p class="mt-2 text-slate-700">Learn to build a responsive page.</p>
  <a class="mt-4 inline-block font-medium text-blue-700 underline" href="/workshop">
    Details
  </a>
</article>
```

The outer padding separates content from the border. The paragraph and link have top margins. The link color and underline make it recognizable. Open developer tools and inspect the padding and margins to verify the result.

## Key takeaways

- HTML expresses structure and semantics; CSS controls presentation.
- Tailwind utilities map to CSS properties and still participate in the CSS cascade.
- Padding is inside the border; margin is outside it.
- Browser developer tools help distinguish missing rules from overridden rules.
- Test layouts at multiple viewport widths and prefer semantic HTML.

## References

- [Tailwind CSS: styling with utility classes](https://tailwindcss.com/docs/styling-with-utility-classes)
- [MDN: HTML basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
- [MDN: CSS first steps](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
- [MDN: the box model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model)