# UI Devtools engineering

Keep package ownership across CodeBlock, Playground, playground-core and the Vite plugin. Keep the published entry points, CSS exports and declarations compatible with the supported CodeMonster UI consumers. For affected entry points, verify SSR import and rendering without browser globals and verify bundled imports and styles against packed workspace tarballs.

For changes affecting Playground, verify both Vite preparation and actual preview behavior in the supported browser, including initialization, an edit and an error. Preserve the iframe isolation and message contract. Apply independent browser, accessibility and security checks when a change affects their respective surfaces.

Use the read-only Checks workflow for clean install, lint, workspace checks and pack inspection on PRs and main. For focused local verification use the same commands in an isolated worktree. Package publication requires the existing package tag process and release authority. Use the central Engineering evidence store for temporary builds, preview traces and package archives, and apply the Core closure policy after acceptance.
