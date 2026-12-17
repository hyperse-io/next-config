# @hyperse/next-config

## 1.0.9

### Patch Changes

- [`90d4f4a`](https://github.com/hyperse-io/next-config/commit/90d4f4ac4be9d597b81d85ac4bf5afd9e8cbb5f1) Thanks [@tianyingchun](https://github.com/tianyingchun)! - fix: use default import for `picocolors` so the ESM build works at runtime

  - Fix `printEnv` to import `picocolors` via its default export, avoiding the Node ESM error `Named export 'cyan' not found` when loading `dist/index.js`
  - Upgrade toolchain and dev dependencies (Yarn 4.19, Changesets 3.2, Commitizen 6, ESLint 10, Next 16, Vitest 5, tsup 9)
  - Align CI Node.js version to 22.x and update the Changesets config schema URL

## 1.0.8

### Patch Changes

- [`ee62ab5`](https://github.com/hyperse-io/next-config/commit/ee62ab5fc903d9da309353e5bd2270ea85c74116) Thanks [@tianyingchun](https://github.com/tianyingchun)! - chore: 🔧 upgrade dependencies and tooling

  - Upgrade Zod to v4.6.7 and pin TypeScript to 6.x
  - Upgrade Yarn to v4.18.1 and refresh devDependencies (Next 16, ESLint 10, Vitest 5, tsup 9)
  - Pass `YARN_NPM_AUTH_TOKEN` in the release workflow so Yarn Berry can authenticate against npm when publishing

## 1.0.7

### Patch Changes

- [`ce022ef`](https://github.com/hyperse-io/next-config/commit/ce022ef28dc9a41c8b8bc52c906a5aa09bfa8cd9) Thanks [@tyc15129](https://github.com/tyc15129)! - update dependencies and upgrade Yarn to v4.9.4

## 1.0.6

### Patch Changes

- [#6](https://github.com/hyperse-io/next-config/pull/6) [`9653389`](https://github.com/hyperse-io/next-config/commit/96533898dc00f5d5a1227604316f175b34bf3472) Thanks [@tclxshunquan-wang](https://github.com/tclxshunquan-wang)! - Upgrade Zod from v3 to v4 and update dependencies
  - **Breaking Change**: Upgrade Zod from `^3.25.67` to `^4.0.17`
  - **Breaking Change**: Update import statements from `zod/v4` to `zod` in source files
  - Update various dev dependencies to their latest versions:
    - `@hyperse/eslint-config-hyperse`: `^1.4.5` → `^1.4.6`
    - `@types/node`: `^24.0.4` → `^24.2.1`
    - `eslint`: `^9.29.0` → `^9.33.0`
    - `lint-staged`: `^16.1.2` → `^16.1.5`
    - `next`: `^15.3.4` → `^15.4.6`
    - `react`: `^19.1.0` → `^19.1.1`
    - `react-dom`: `^19.1.0` → `^19.1.1`
    - `typescript`: `^5.8.3` → `^5.9.2`

## 1.0.5

### Patch Changes

- [`c90052b`](https://github.com/hyperse-io/next-config/commit/c90052b12794fe5f8a25ab28d919b089b3db4945) Thanks [@tianyingchun](https://github.com/tianyingchun)! - refactor to zod 4

## 1.0.4

### Patch Changes

- [`d780197`](https://github.com/hyperse-io/next-config/commit/d7801977b9b69bac0191f6d5d2de48de52a798de) Thanks [@tianyingchun](https://github.com/tianyingchun)! - add `.cjs` exports

## 1.0.3

### Patch Changes

- [`8310fb5`](https://github.com/hyperse-io/next-config/commit/8310fb545c5ee9e1b4c4a272f559595c8f92f7a7) Thanks [@tianyingchun](https://github.com/tianyingchun)! - Named export 'cyan' not found. The requested module 'picocolors'

## 1.0.2

### Patch Changes

- [`32b432e`](https://github.com/hyperse-io/next-config/commit/32b432e45211c6381ce5ef9861f4854d4fac3262) Thanks [@tianyingchun](https://github.com/tianyingchun)! - Named export 'cyan' not found. The requested module 'picocolors'

## 1.0.1

### Patch Changes

- [`e93c09d`](https://github.com/hyperse-io/next-config/commit/e93c09db37be6847becc6da96a0534b4e892ee5c) Thanks [@tianyingchun](https://github.com/tianyingchun)! - migrate from `next-mate`
