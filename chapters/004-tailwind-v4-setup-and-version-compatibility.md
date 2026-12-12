# Chapter 004: Tailwind v4 Setup and Version Compatibility

Tailwind has changed across major versions. Before copying a setup guide, identify the version the project uses. The current official documentation describes Tailwind CSS v4. A v3 tutorial may show valid code for an older project, but its installation steps and configuration model can differ substantially.

## Check the installed version

In an npm-based project, inspect `package.json` and the lockfile, or ask npm which package is installed:

```sh
npm ls tailwindcss
```

The dependency entry may look like this:

```json
{
  "devDependencies": {
    "tailwindcss": "^4.0.0"
  }
}
```

Use the version actually installed, not just the latest version in a tutorial. If the project uses a different package manager, use its equivalent package-inspection command. A lockfile pins the resolved dependency versions, so preserve and review it during upgrades.

## What changed in v4 at a high level

Tailwind v4 is designed around modern CSS and a CSS-first configuration style. The common CSS entry point imports Tailwind with:

```css
@import "tailwindcss";
```

Many customizations can be defined with CSS theme variables and directives. The JavaScript configuration file is still supported for backward compatibility, but v4 does not automatically detect it in the same way older setups did; it can be loaded explicitly with `@config` when needed.

Installation packages also differ by integration. For example, v4 has dedicated packages for Vite, PostCSS, and the CLI. Check the guide matching your build tool rather than installing packages from a v3 tutorial.

## Browser requirements are a project decision

The official v4 compatibility guide lists minimum browser versions because v4 relies on modern CSS features. If an application must support older browsers, confirm the target browsers before upgrading. The official migration guidance recommends staying on Tailwind v3.4 for projects that cannot support v4's browser baseline.

This is not only a Tailwind choice. A project may also depend on browser APIs, CSS features, or JavaScript syntax with their own support requirements. Write down the supported browser set and test the actual application in those environments.

## Distinguish v3 and v4 examples

A v3 stylesheet often begins with directives like:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

A typical v4 entry point instead uses:

```css
@import "tailwindcss";
```

The v3 setup may use `tailwind.config.js`, a PostCSS plugin entry named `tailwindcss`, and an `autoprefixer` plugin. In v4, the PostCSS integration lives in a separate `@tailwindcss/postcss` package, and CSS import handling and vendor prefixing are integrated into Tailwind's processing. Do not mix these instructions without checking the migration guide.

## A simple version-check routine

1. Open `package.json` and identify the declared Tailwind version.
2. Run the package manager's list command to confirm the installed version.
3. Look at the CSS entry point and build configuration.
4. Read the official installation guide for that integration and version.
5. Make changes in a branch, run the build, and inspect the diff.
6. Test important pages and target browsers before merging an upgrade.

## Example: recognize a mismatched setup

Suppose `package.json` contains Tailwind v4, while the stylesheet contains the three `@tailwind` directives and the PostCSS config lists `tailwindcss` directly as a plugin. This is a sign the project may still have a v3-style setup. It is not a reason to blindly edit files: confirm which packages are installed, then follow the official v4 guide for the selected bundler or PostCSS integration.

## Exercises and answers

### Exercise 1
Why should you check the Tailwind version before following a tutorial?

**Answer:** Installation, CSS entry points, configuration behavior, package names, and some defaults changed between major versions. A tutorial for a different version can lead to a broken build.

### Exercise 2
What is the common v4 CSS import statement?

**Answer:** `@import "tailwindcss";` in the project's CSS entry point.

### Exercise 3
A project must support browsers older than the v4 compatibility baseline. What should you do before upgrading?

**Answer:** Check the official compatibility requirements and the application's browser-support policy. If older browsers are required, evaluate staying on v3.4 or another supported strategy and test before making a change.

### Exercise 4
Is `tailwind.config.js` impossible to use in v4?

**Answer:** No. It remains supported for backward compatibility, but it is not automatically detected in the same manner. The official v4 upgrade guide describes explicitly loading it with `@config`.

## Challenge: create a version note for a project

Inspect a practice app and write a four-line note recording: installed Tailwind version, build tool, CSS entry file, and supported browser requirement. Then compare each setup file with the matching official guide.

**Sample answer:**

```text
Tailwind: 4.x (confirmed with npm ls tailwindcss)
Build tool: Vite
CSS entry: src/style.css, containing @import "tailwindcss";
Browser support: agreed project baseline, verified against Tailwind v4 compatibility docs
```

The exact values should come from the project you inspected. Do not copy the sample version or browser list without checking.

## Key takeaways

- Confirm the installed version and build integration before changing setup.
- Tailwind v4 uses a CSS-first workflow and dedicated integration packages.
- v3 tutorials can contain version-specific instructions that do not fit v4.
- Browser support is an explicit compatibility decision.
- Perform upgrades in a branch, review the diff, build, and test.

## References

- [Tailwind CSS upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
- [Tailwind CSS installation guides](https://tailwindcss.com/docs/installation)
- [Tailwind CSS compatibility](https://tailwindcss.com/docs/compatibility)
- [Tailwind CSS theme variables](https://tailwindcss.com/docs/theme)