---
'@hyperse/next-config': patch
---

fix: use default import for `picocolors` so the ESM build works at runtime

- Fix `printEnv` to import `picocolors` via its default export, avoiding the Node ESM error `Named export 'cyan' not found` when loading `dist/index.js`
- Upgrade toolchain and dev dependencies (Yarn 4.19, Changesets 3.2, Commitizen 6, ESLint 10, Next 16, Vitest 5, tsup 9)
- Align CI Node.js version to 22.x and update the Changesets config schema URL
