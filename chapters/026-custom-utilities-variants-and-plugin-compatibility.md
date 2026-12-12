# Chapter 026: Custom Utilities, Variants, and Plugin Compatibility

A project can extend Tailwind with custom utilities, custom variants, or plugins. In Tailwind v4, CSS directives are the usual way to express new design tokens and reusable utility behavior. Older JavaScript configuration and plugin setups can often be loaded for compatibility, but should be reviewed carefully.

## Choose between a utility and a variant

A **utility** represents a style declaration or small group of declarations, such as a custom tab size:

```css
@utility tab-4 {
  tab-size: 4;
}
```

A **variant** represents a condition under which utilities apply, such as a theme state:

```css
@custom-variant theme-midnight (&:where([data-theme="midnight"] *));
```

The utility can be used as `tab-4`; the variant can prefix other utilities, such as `theme-midnight:bg-slate-950`. Keep these concepts separate: a utility answers “what style?” and a variant answers “under what condition?”

## Load a legacy plugin when necessary

Some projects still rely on JavaScript plugins. Tailwind v4 provides an `@plugin` directive for compatibility:

```css
@import "tailwindcss";
@plugin "@tailwindcss/typography";
```

The package must be installed, and the plugin must support the version and build integration in use. Review the plugin's official documentation and release notes. Do not assume every v3 plugin works unchanged in v4.

## Load a JavaScript config intentionally

If a project still needs a legacy config file, `@config` can load it:

```css
@import "tailwindcss";
@config "../tailwind.config.js";
```

This helps with incremental migration. However, v4 does not automatically detect JavaScript config in the same way as v3, and some legacy options are unsupported. Prefer moving new theme definitions to `@theme` and modern source configuration rather than growing a mixed setup indefinitely.

## Incremental migration strategy

1. Make a branch and confirm the installed version.
2. Inventory custom utilities, variants, plugins, and config options.
3. Read the compatibility notes for each dependency.
4. Load only the legacy pieces that are still required.
5. Move shared tokens and simple extensions to CSS where practical.
6. Build, check generated styles, and compare important pages.
7. Remove compatibility configuration only after confirming it is unused.

A project can migrate gradually. The goal is not to rewrite every config file in one day; it is to make each compatibility boundary visible and testable.

## Avoid plugin overload

Plugins can add features, but every dependency adds maintenance and compatibility work. Before installing one, check whether core utilities already solve the need, whether the plugin is maintained, and whether it works with the project's Tailwind version. Keep the package lockfile updated and avoid loading the same plugin through multiple configuration paths.

## Exercises and answers

### Exercise 1
What is the difference between a utility and a variant?

**Answer:** A utility describes a style; a variant describes a condition in which one or more utilities apply.

### Exercise 2
What does `@plugin` do in a v4 stylesheet?

**Answer:** It loads a legacy JavaScript-based Tailwind plugin for compatibility. The package must be installed and compatible with the project.

### Exercise 3
Why might a v3 plugin fail in a v4 project?

**Answer:** The plugin may depend on APIs or configuration behavior that changed. Check its maintenance status and compatibility documentation.

### Exercise 4
Should every JavaScript config value be copied to CSS immediately during migration?

**Answer:** No. Inventory what is used, migrate intentionally, verify behavior, and keep necessary compatibility while removing unused settings safely.

## Challenge: write a compatibility checklist

A project has an old config with a custom color, a plugin, and a safelist. Write the steps you would take before upgrading it to v4.

**Sample answer:**

1. Confirm the current Tailwind version and create a migration branch.
2. Check whether the color is used; move it to an appropriate `@theme` token if suitable.
3. Check the plugin's v4 support and load it using the documented compatibility approach only if needed.
4. Review how the safelist should be expressed in the new version; v4 documents `@source inline()` for including candidates.
5. Build and test each route or component that relies on those utilities.
6. Review the diff and remove legacy config only after output is verified.

## Key takeaways

- CSS `@utility` and `@custom-variant` are clear extension points for v4.
- Legacy plugins and config can be loaded, but compatibility is not guaranteed.
- Use an incremental, testable migration instead of mixing config styles casually.
- Check plugin maintenance, version support, and duplicate loading.
- The official upgrade guide is essential for migration-specific options.

## References

- [Adding custom utilities](https://tailwindcss.com/docs/adding-custom-styles#adding-custom-utilities)
- [Adding custom variants](https://tailwindcss.com/docs/adding-custom-styles#adding-custom-variants)
- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives)
- [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide)