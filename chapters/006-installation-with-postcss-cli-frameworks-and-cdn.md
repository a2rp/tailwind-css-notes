# Chapter 006: PostCSS, CLI, Framework Guides, and CDN

Vite is not the only way to use Tailwind. Tailwind v4 also provides a PostCSS integration and a command-line interface. Many frameworks have their own guide that connects the right integration to the framework's build process. Choose one path that fits your project; do not install every integration at once.

## Option A: use Tailwind as a PostCSS plugin

PostCSS is a tool that processes CSS through plugins. Tailwind v4's PostCSS plugin is a separate package named `@tailwindcss/postcss`.

Install the packages:

```sh
npm install tailwindcss @tailwindcss/postcss postcss
```

Create or update the PostCSS configuration, for example `postcss.config.mjs`:

```js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

Then import Tailwind in the CSS entry file your application already processes:

```css
@import "tailwindcss";
```

The framework or build tool must actually run PostCSS on that file. Check its documentation if the file is not being processed. In v3, examples often put `tailwindcss` itself in the PostCSS plugin list; the v4 plugin package is different.

## Option B: use the standalone Tailwind CLI

The CLI is useful for a simple static site or for learning how input CSS becomes an output stylesheet. Install the CLI package:

```sh
npm install tailwindcss @tailwindcss/cli
```

Create an input CSS file, such as `src/input.css`:

```css
@import "tailwindcss";
```

Run the compiler and keep it watching for changes:

```sh
npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css --watch
```

Link the output file from your HTML:

```html
<link href="./src/output.css" rel="stylesheet">
```

The `-i` option names the CSS input; `-o` names the generated output; `--watch` tells the CLI to reprocess files while you work. In a real project, you may want to place generated output in a build directory and use the project's scripts instead of remembering the command.

## Option C: follow a framework guide

Framework builds manage their own entry files and development commands. A setup for Laravel may differ from an Astro or SvelteKit setup. Use the official framework guide when available, then identify these integration points:

1. Which package is installed?
2. Which build plugin or CSS processor is configured?
3. Where is Tailwind imported?
4. Which command starts the development build?
5. How does the framework include the compiled CSS?

This checklist helps you understand the setup rather than blindly copying configuration.

## Option D: use the browser CDN for a quick experiment

The official Play CDN can be convenient for trying a small idea in a temporary HTML page. It is not the recommended production setup because a real application needs a build pipeline that can generate and optimize its CSS for its source files. Use the current official CDN instructions rather than a package snippet from an old tutorial, because CDN URLs and behavior can change.

A CDN experiment helps answer questions such as “What does this utility look like?” It does not teach you how your app's installed build integration works.

## Do not mix setup recipes

Avoid combining a v3 PostCSS config, a v4 Vite plugin, and a CLI output command in one project unless you have a specific reason. Choose a primary integration and ensure the app loads the stylesheet produced by that integration. Duplicate CSS pipelines can lead to stale styles, confusing output, or unnecessary processing.

## Troubleshooting

- **PostCSS error says the plugin moved:** confirm the config uses `@tailwindcss/postcss`, not the old v3 plugin name.
- **CLI command is not found:** install the dedicated `@tailwindcss/cli` package and run it with `npx` or a package script.
- **Output exists but page is unstyled:** confirm the HTML links to the generated output file, not just the input CSS.
- **Framework does not update:** restart its dev server after changing configuration and read the terminal output.
- **CDN demo works but app does not:** the app's installed build configuration is separate; reproduce the setup in the framework project.

## Exercises and answers

### Exercise 1
Which PostCSS package is used for the Tailwind v4 PostCSS integration?

**Answer:** `@tailwindcss/postcss`.

### Exercise 2
In the CLI example, what do `-i` and `-o` mean?

**Answer:** `-i` identifies the input CSS file; `-o` identifies the generated output CSS file.

### Exercise 3
Why is a browser CDN experiment not a substitute for a production build setup?

**Answer:** It does not demonstrate or provide the project's normal source scanning, build integration, and optimized output workflow. Follow the official production installation guide for the chosen framework.

### Exercise 4
The CLI created `output.css`, but the page has no Tailwind styling. What should you check?

**Answer:** Check that the HTML links to the correct output path, that the CLI processed the input file, and that the source files containing the utilities were detected.

## Challenge: choose the right integration

You have a static HTML folder with no existing build tool, and you want a local generated stylesheet. Which path fits, and what are its three main steps?

**Answer:** The standalone CLI is a reasonable fit. Install `tailwindcss` and `@tailwindcss/cli`, create an input CSS file importing Tailwind, then compile it to an output file and link that output from the HTML. For a framework-managed app, prefer its official guide instead.

## Key takeaways

- Tailwind v4 has separate Vite, PostCSS, and CLI integrations.
- Follow the guide for your actual build tool and framework.
- Link the generated CSS output, not merely the input stylesheet.
- The CDN is useful for a quick experiment; use a project build pipeline for production.
- Avoid mixing old v3 configuration with v4 setup without an explicit migration plan.

## References

- [Install with PostCSS](https://tailwindcss.com/docs/installation/using-postcss)
- [Install with the Tailwind CLI](https://tailwindcss.com/docs/installation/tailwind-cli)
- [Framework guides](https://tailwindcss.com/docs/installation/framework-guides)
- [Play CDN](https://tailwindcss.com/docs/installation/play-cdn)
- [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide)