# Chapter 032: Debugging Styles and Common Mistakes

When a Tailwind class does not appear to work, diagnose the pipeline step by step. Randomly adding more classes often makes the cause harder to find. Separate “class not generated” from “rule generated but overridden” and “layout behaving differently than expected.”

## Step 1: check the build

Read the terminal output from the development server. Confirm the correct project command is running and there is no CSS or configuration error. If the app did not rebuild after a configuration change, restart it and inspect the message.

## Step 2: confirm the stylesheet is loaded

In browser developer tools, inspect the Network panel and confirm the compiled stylesheet loaded successfully. Check that the page includes the intended CSS entry and does not link to an old output file.

## Step 3: check source detection

Search the repository for the complete class string. Tailwind scans source text and does not evaluate runtime-built names. Check whether the file is ignored or outside the scan scope. Register external packages with `@source` when necessary.

## Step 4: check spelling and utility support

A class can look plausible but still be misspelled or unsupported. Search the official utility docs by CSS property. Confirm the correct syntax for the installed Tailwind version, especially when using an older tutorial.

## Step 5: inspect the computed styles

Select the element in developer tools. If the generated rule exists but is crossed out, another declaration may win because of cascade, specificity, importance, or CSS layer behavior. Find the winning declaration and its source instead of adding arbitrary `!important` rules.

## Step 6: inspect parent layout and content

A child width may be controlled by a flex/grid parent, a min-size, intrinsic image dimensions, or unbreakable content. A large z-index cannot escape a lower stacking context. A sticky item may be constrained by its scroll ancestor. Inspect ancestors, computed sizes, and overflow values.

## Common mistake: dynamically constructed classes

Avoid:

```jsx
<div className={`text-${size}-700`}>Title</div>
```

Use full candidate strings:

```jsx
const sizes = {
  small: "text-sm",
  large: "text-lg",
};

<div className={`${sizes[size] ?? sizes.small} font-semibold`}>Title</div>
```

## Common mistake: treating class order as CSS precedence

`p-4 p-8` is a conflict, but the last token in the HTML attribute is not a guaranteed override. Remove the unintended class or use the project's documented merge strategy. Then confirm computed values.

## Common mistake: expecting a utility to create behavior

`cursor-pointer` does not create a click handler. `hidden` does not open a menu when clicked. `hover:` cannot implement touch interactions. Use JavaScript and semantic HTML for behavior; use utilities for appearance.

## Common mistake: using old version instructions

If a v3 directive or config fails in a v4 project, compare the package setup, CSS import, plugin name, and source detection with the official upgrade guide. Record the installed version so contributors can follow matching documentation.

## Exercises and answers

### Exercise 1
A complete class string appears in the source but no rule exists in the generated CSS. Which areas should you inspect?

**Answer:** Check source detection, stylesheet import, build execution, class spelling, and whether the class is supported in the installed version.

### Exercise 2
The rule exists but is crossed out in developer tools. What does that usually indicate?

**Answer:** Another declaration wins the cascade. Inspect specificity, importance, CSS layers, and the winning rule's source.

### Exercise 3
Why does a huge `z-index` sometimes fail to move a menu above another element?

**Answer:** Stacking contexts constrain children. The menu may be trapped in an ancestor context below the competing element.

### Exercise 4
What should you use instead of adding `!important` immediately?

**Answer:** Inspect the computed style and identify the cascade conflict, then remove the unintended rule or fix the style ownership deliberately.

## Challenge: troubleshoot a missing style

A React badge uses `bg-${tone}-100`, but no background appears. Write a likely diagnosis and a fix.

**Answer:** Tailwind scans source text and cannot infer all runtime string combinations. Replace the concatenation with an explicit map containing full candidates such as `bg-emerald-100` and `bg-amber-100`, ensure the component file is scanned, rebuild, then inspect the generated and computed CSS.

## Debugging checklist

- Correct version and integration?
- Build process running successfully?
- Stylesheet loaded in the page?
- Complete class string in a scanned source file?
- Correct utility syntax and spelling?
- Competing declaration or stacking context?
- Parent, intrinsic size, or overflow affecting the result?

## Key takeaways

- Diagnose the build, stylesheet, source scan, generated rule, cascade, and layout in that order.
- Complete static class names are easiest to detect.
- Inspect computed styles instead of guessing.
- A visual utility does not create interaction behavior.
- Check version-specific syntax before following old tutorials.

## References

- [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives)
- [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
- [MDN: CSS cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)