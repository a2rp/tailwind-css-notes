# Chapter 005: Installing Tailwind CSS with Vite

Vite is a development server and build tool. Tailwind's official guide recommends its dedicated Vite plugin for a direct integration. This chapter uses the Tailwind v4 setup shown in the current documentation. If your existing project uses a different Vite or Tailwind version, check that project's guide first.

## What the setup pieces do

- `tailwindcss` provides Tailwind's framework and utility generation.
- `@tailwindcss/vite` connects Tailwind to Vite's build pipeline.
- `vite.config.js` or `vite.config.ts` registers the plugin.
- A CSS entry file imports Tailwind.
- Your HTML or components use utility classes.
- `npm run dev` starts Vite so you can see changes while working.

## Create a Vite project

If you do not already have an app, create one using Vite's project command and enter the folder:

```sh
npm create vite@latest my-tailwind-app
cd my-tailwind-app
```

Follow the prompts to select a framework or a plain JavaScript starter. Install the project's dependencies if the scaffold asks you to:

```sh
npm install
```

## Install Tailwind's Vite integration

Add the framework and its Vite plugin as project dependencies:

```sh
npm install tailwindcss @tailwindcss/vite
```

These commands modify `package.json` and the package lockfile. Keep both under version control so another developer can install the same dependency tree.

## Register the plugin

For a JavaScript Vite config, a minimal setup looks like this:

```js
import { defineConfig } from "vite";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

If the project already has plugins, keep them in the array and add `tailwindcss()` rather than replacing the existing configuration. The TypeScript config uses the same idea and may include a type annotation depending on the scaffold.

## Import Tailwind from the CSS entry

Find the stylesheet that the app already imports, such as `src/style.css` or `src/index.css`, and add:

```css
@import "tailwindcss";
```

Make sure the application's JavaScript entry imports this CSS file. A Vite scaffold often has a line similar to `import "./style.css";` in `src/main.js` or `src/main.ts`. If the CSS file is never imported, the browser cannot load the generated styles.

## Try a utility in the page

For a plain Vite HTML starter, edit the page content:

```html
<h1 class="text-3xl font-bold underline">Hello Tailwind</h1>
<p class="mt-3 text-slate-600">The Vite plugin is generating my CSS.</p>
```

For React, place the same class strings on JSX elements. The CSS class attribute in JSX is named `className`:

```jsx
export default function App() {
  return (
    <main className="p-8">
      <h1 className="text-3xl font-bold underline">Hello Tailwind</h1>
      <p className="mt-3 text-slate-600">The Vite plugin is generating my CSS.</p>
    </main>
  );
}
```

## Start the development server

Run the script provided by the Vite scaffold:

```sh
npm run dev
```

Open the local address printed by the command. Edit text or classes and confirm the browser updates. Stop the server with `Ctrl+C` in the terminal when finished. For a production bundle, use the scaffold's build script, commonly `npm run build`.

## Troubleshooting checklist

- **Unknown plugin package:** verify `@tailwindcss/vite` appears in dependencies and `npm install` completed.
- **No Tailwind styles:** confirm `tailwindcss()` is in the active Vite config and the CSS file imports Tailwind.
- **CSS file is not loaded:** confirm the app entry imports the stylesheet.
- **Only some classes work:** check spelling and whether the component file is within the source detection scope.
- **A stale server is running:** stop it, restart `npm run dev`, and read the terminal output.
- **Following a v3 tutorial:** compare every package and CSS directive with the v4 Vite guide.

## Exercises and answers

### Exercise 1
Which package connects Tailwind to Vite in this v4 setup?

**Answer:** `@tailwindcss/vite`.

### Exercise 2
Where does `@import "tailwindcss";` belong?

**Answer:** In the CSS entry file that the app loads, such as `src/style.css`.

### Exercise 3
The config contains the plugin, but no styles appear. Name two files or connections to inspect.

**Answer:** Verify the CSS entry contains the import and verify the JavaScript app entry imports that CSS file. Then confirm the development server starts without build errors.

### Exercise 4
Why should you keep `package.json` and the lockfile?

**Answer:** They record project dependencies and resolved versions so collaborators and CI can install a reproducible setup.

## Challenge: verify a fresh Vite setup

Create a small Vite project and add a heading with a colored background, padding, and rounded corners. Verify the result, then list the three integration points you changed.

**Sample solution:**

```html
<h1 class="rounded-lg bg-indigo-700 p-5 text-2xl font-bold text-white">
  Tailwind is ready
</h1>
```

The integration points are: install `tailwindcss` and `@tailwindcss/vite`; register `tailwindcss()` in the Vite config; import Tailwind in the app's loaded CSS entry. A fourth useful check is ensuring the app entry imports that CSS and that `npm run dev` is running.

## References

- [Official installation guide: Vite](https://tailwindcss.com/docs/installation/using-vite)
- [Tailwind CSS installation overview](https://tailwindcss.com/docs/installation)
- [Vite getting started](https://vite.dev/guide/)