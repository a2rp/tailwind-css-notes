# Chapter 035: Migrating from Tailwind v3 to v4

Tailwind v4 is a major-version upgrade. The official upgrade tool can automate many changes, but projects still need a careful review and test. Do not run a migration directly on your only working copy or deploy the result without checking it.

## Prepare before upgrading

1. Confirm the current version and read the official upgrade guide.
2. Create a new Git branch and ensure the working tree is clean.
3. Record supported browser requirements; v4 has a modern browser baseline.
4. Run existing tests and save screenshots of important pages if available.
5. Review custom plugins, JavaScript config, PostCSS setup, and dynamically generated classes.

A clean baseline helps you distinguish migration changes from pre-existing issues.

## Use the upgrade tool carefully

The official guide describes a migration tool invoked with:

```sh
npx @tailwindcss/upgrade
```

The guide notes that the upgrade tool requires Node.js 20 or higher. It can update dependencies, move configuration, and adjust template files, but complex projects may need manual changes. Run it only on the migration branch, then review every changed file and resolve questions before merging.

## Understand the major setup changes

Common differences include:

- v3 stylesheets often use `@tailwind base`, `@tailwind components`, and `@tailwind utilities`; v4 commonly imports with `@import "tailwindcss";`.
- The PostCSS integration moved to `@tailwindcss/postcss`; Vite projects can use `@tailwindcss/vite`; the CLI is a separate package.
- Theme customization is CSS-first with `@theme` for many projects.
- Source detection is automatic in common setups but can require `@source` for external directories.
- Some defaults and utility names changed; review the complete guide rather than assuming visual output is identical.
- Legacy JavaScript configuration can be loaded for compatibility, but some options are unsupported or behave differently.

These are categories to check, not a substitute for the complete upgrade documentation.

## Review application behavior

After running the tool:

1. Inspect `package.json` and the lockfile.
2. Verify the build integration and CSS entry point.
3. Search for old directives and deprecated utilities.
4. Check dynamic class construction and source paths.
5. Build every important route and inspect console errors.
6. Compare screenshots for spacing, color, typography, and responsive layouts.
7. Test keyboard focus, forms, dark mode, and supported browsers.

Pay special attention to hover behavior on touch devices and any custom plugin output. A successful build is necessary, but visual and interaction checks are still required.

## Roll back safely

Because the work happened on a branch, you can fix forward or discard the branch without losing the original project state. Keep the branch until the migrated app has passed tests and review. Do not delete the old configuration until you are sure no integration still reads it.

## Exercises and answers

### Exercise 1
Why should the migration happen on a separate branch?

**Answer:** It preserves the working version and makes the migration diff easy to review, test, and discard if needed.

### Exercise 2
What runtime version is required by the official upgrade tool according to its guide?

**Answer:** Node.js 20 or higher.

### Exercise 3
Does the upgrade tool guarantee that every complex project works without manual review?

**Answer:** No. It automates much of the work, but complex projects may require manual changes and testing.

### Exercise 4
Name three things to test after migration.

**Answer:** Build output, source detection, responsive pages, forms, keyboard focus, dark mode, plugins, browser support, or visual regressions are all valid checks.

## Challenge: write a migration plan

Create a short plan for a v3 app with a custom theme, one plugin, and a shared UI package. Include preparation, migration, verification, and rollback.

**Sample answer:**

1. Create a migration branch, confirm Node version, run the existing test/build, and capture key screens.
2. Check the plugin's v4 support and identify theme tokens and shared-package scan paths.
3. Run the official upgrade tool and review the dependency, CSS, and config diffs.
4. Move shared tokens to `@theme` where appropriate and add `@source` for the UI package if it is not detected.
5. Build and test routes, visual states, keyboard behavior, and required browsers.
6. Keep the original branch available until review passes; merge only after the migration checklist is complete.

## Key takeaways

- Treat v3-to-v4 as a reviewed major migration.
- Use the upgrade tool on a clean branch and meet its Node.js requirement.
- Review integration packages, CSS import, theme, source detection, plugins, and browser support.
- Test both build success and actual visual/interactive behavior.
- Preserve an easy rollback until the migrated app is accepted.

## References

- [Official Tailwind CSS upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
- [Tailwind CSS compatibility](https://tailwindcss.com/docs/compatibility)
- [Tailwind CSS installation guides](https://tailwindcss.com/docs/installation)