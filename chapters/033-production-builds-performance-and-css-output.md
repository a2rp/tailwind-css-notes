# Chapter 033: Production Builds, Performance, and CSS Output

A development server is designed for rapid feedback. A production build creates the assets that should be deployed. Tailwind scans sources and generates styles for detected utility candidates; the production build then processes the app according to the selected bundler and deployment setup.

## Use the project's production command

A Vite project commonly provides a build script:

```sh
npm run build
```

Run the command defined by the project rather than assuming every framework uses the same script. Review the output for compilation errors and verify the generated assets are in the expected directory. Use the framework's preview or local server command to inspect the production result before deployment.

## Keep source detection accurate

A missing class in production often means the file containing it was not scanned or the class was constructed dynamically. Keep complete utility names in source, register shared packages with `@source` when required, and verify that generated content from a CMS or component library is handled intentionally.

Avoid broad manual safelists as a substitute for understanding source paths. If content is generated at runtime and cannot appear in source text, use the documented `@source inline()` approach for known candidates or redesign the style mapping so the required complete strings are available.

## Keep the dependency and build output reproducible

Commit `package.json` and the appropriate lockfile. Use the package manager's frozen or reproducible installation mode in continuous integration. A successful local development server does not guarantee the CI install or production build will work.

Tailwind itself generates CSS, while the bundler handles the rest of the app assets. Avoid adding duplicate Tailwind processing pipelines. Check package versions and remove obsolete v3 PostCSS plugins when migrating to a v4 integration.

## Measure before optimizing

Do not guess that a page is slow because of Tailwind classes. Large images, JavaScript bundles, fonts, network requests, layout shifts, and third-party scripts are common performance causes. Use browser performance and network tools, then target the actual bottleneck.

Keep class strings and component structure understandable. Excessively dynamic runtime style systems can complicate scanning and caching. Reusing theme tokens and components helps consistency, though performance should still be measured in the real app.

## Production checklist

- Use the documented production build command.
- Run a clean dependency install in CI or a fresh environment.
- Confirm Tailwind source paths include app and shared components.
- Verify dynamic candidates and external content are included intentionally.
- Inspect the built page, not only the dev server.
- Check asset paths, caching, accessibility, and supported browsers.
- Measure page performance before changing styles to optimize it.

## Exercises and answers

### Exercise 1
Why is testing only with `npm run dev` insufficient before deploying?

**Answer:** The production build uses a different build path and output directory, and may reveal missing source candidates, asset path issues, or build errors.

### Exercise 2
What is a common cause of a utility missing only in production?

**Answer:** Its source file may not be detected or its class name may be dynamically assembled from fragments, so Tailwind did not generate the candidate.

### Exercise 3
Should you optimize Tailwind before measuring the page?

**Answer:** No. Measure first; large assets, network requests, JavaScript, fonts, and third-party code may be the real bottleneck.

### Exercise 4
What files help make CI dependency installation reproducible?

**Answer:** `package.json` and the package manager's lockfile, used with the matching reproducible install command.

## Challenge: create a release checklist

Write a short checklist for preparing a Tailwind site release. It must include building, source detection, a production preview, and one performance check.

**Sample answer:**

1. Install dependencies from the lockfile in a clean environment.
2. Run the framework's production build.
3. Check that app and shared-package sources are scanned.
4. Preview the production output and test key routes and responsive states.
5. Check network requests and largest images with browser developer tools.
6. Verify accessibility, browser support, and no missing styles before deploy.

## Key takeaways

- Build and inspect production output before deployment.
- Correct source detection and complete class strings prevent missing utilities.
- Keep dependencies reproducible with a lockfile and clean CI build.
- Measure real performance bottlenecks before optimizing.
- Development success alone does not prove the release is ready.

## References

- [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Installation guides](https://tailwindcss.com/docs/installation)
- [Vite production build](https://vite.dev/guide/build.html)
- [Chrome DevTools performance](https://developer.chrome.com/docs/devtools/performance/)