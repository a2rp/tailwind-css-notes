# Chapter 034: Browser Support and Compatibility Decisions

Tailwind's generated CSS is interpreted by browsers. The browser support of a project depends on both Tailwind's requirements and the CSS, JavaScript, and framework features used by the rest of the application. Compatibility should be an explicit project decision, not an assumption based on the developer's own browser.

## Tailwind v4 browser baseline

The official Tailwind v4 compatibility and upgrade documentation describes support for modern browsers, including Safari 16.4+, Chrome 111+, and Firefox 128+. These requirements are version-specific and can change in later releases, so check the current official compatibility page before using this note as a release policy.

If the product must support older browser versions, the official upgrade guidance recommends evaluating Tailwind v3.4 rather than assuming v4 will work. A framework or third-party dependency may impose additional requirements beyond Tailwind.

## Decide support based on users

Write down which browser versions matter to the product. Consider analytics, contractual requirements, managed devices, assistive technology, and the organization's support policy. Do not add compatibility work for browsers no user needs, but do not silently drop users who are in the agreed support set.

## Test actual behavior

A successful development build does not prove a browser supports every CSS feature. Test critical workflows in representative browsers and devices. Verify layouts, focus, forms, native controls, media, and dark mode. Browser developer tools can emulate some conditions, but real target devices may still reveal differences.

## Progressive enhancement

When possible, design a useful baseline and add enhancements that older supported environments can ignore safely. However, if Tailwind v4 depends on modern CSS features required by the core style system, verify whether the baseline itself is supported. Do not assume every unsupported rule has a harmless fallback.

## Compatibility and accessibility

Some browser modes, such as forced colors, alter author colors so users can see the interface. Test controls and focus indicators in these modes. Use semantic HTML and preserve browser zoom, keyboard access, and native form behavior rather than relying only on custom visual styles.

## Exercises and answers

### Exercise 1
Should a developer use Tailwind's browser compatibility baseline as the only browser policy for an app?

**Answer:** No. The application, framework, JavaScript dependencies, and user requirements may impose additional support requirements.

### Exercise 2
What should a project do if its required browsers are older than the current v4 baseline?

**Answer:** Check the official compatibility guide and evaluate a supported alternative such as Tailwind v3.4, then test the application in the target browsers.

### Exercise 3
Why should you verify the compatibility documentation at release time?

**Answer:** Requirements can change across releases, and this course's version context may become outdated.

### Exercise 4
Name three things beyond basic layout to check in a browser matrix.

**Answer:** Focus indicators, forms and native controls, dark mode, media, zoom, forced colors, or keyboard workflows.

## Challenge: create a browser support note

For a project, document the required browser versions, who decided the policy, how the Tailwind version fits, and which workflows will be tested.

**Sample template:**

```text
Required browser support: [versions from product requirements]
Tailwind version and baseline: [installed version and official docs checked on date]
Additional framework requirements: [documented requirements]
Test plan: layout, navigation, form submission, keyboard focus, dark mode, and critical workflows
Decision owner: [team or product owner]
```

Fill every line using current project evidence. If any required browser is unsupported by the chosen Tailwind version, discuss the version strategy before launch.

## Key takeaways

- Browser support is version-specific and must be checked against current official docs.
- Tailwind v4 targets modern browsers; v3.4 may be appropriate when older browser support is required.
- Application dependencies can raise the effective browser baseline.
- Test critical workflows in the actual supported browser set.
- Preserve keyboard access, zoom, and forced-color usability.

## References

- [Tailwind CSS compatibility](https://tailwindcss.com/docs/compatibility)
- [Tailwind CSS upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
- [MDN: CSS browser compatibility data](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [MDN: forced-colors](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/forced-colors)