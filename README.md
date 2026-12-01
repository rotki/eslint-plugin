# @rotki/eslint-plugin

[![npm version](https://img.shields.io/npm/v/@rotki/eslint-plugin.svg)](https://www.npmjs.com/package/@rotki/eslint-plugin)

An ESLint plugin for rotki projects that provides custom rules and configurations to maintain consistent code quality.

## Overview

This ESLint plugin is designed specifically for rotki projects, drawing inspiration from established plugins like:

- [intlify/eslint-plugin-vue-i18n](https://github.com/intlify/eslint-plugin-vue-i18n)
- [vuetifyjs/eslint-plugin-vuetify](https://github.com/vuetifyjs/eslint-plugin-vuetify)

## Installation

```bash
# Using pnpm (recommended)
pnpm add -D @rotki/eslint-plugin

# Using npm
npm install --save-dev @rotki/eslint-plugin

# Using yarn
yarn add -D @rotki/eslint-plugin
```

## Usage

Use the recommended configuration in your ESLint flat config:

```js
import rotkiPlugin from '@rotki/eslint-plugin';

export default [
  rotkiPlugin.configs['recommended-flat'],
];
```

Or configure individual rules:

```js
import rotkiPlugin from '@rotki/eslint-plugin';
import * as jsoncParser from 'jsonc-eslint-parser';

export default [
  {
    plugins: { '@rotki': rotkiPlugin },
  },
  {
    files: ['**/src/locales/*.json'],
    languageOptions: { parser: jsoncParser },
    rules: {
      '@rotki/no-unused-i18n-keys': ['error', {
        src: 'src',
        extensions: ['.ts', '.vue'],
        ignoreKeys: ['backend_mappings.*'],
      }],
    },
  },
];
```

## Rules

See the [full list of available rules](https://rotki.github.io/eslint-plugin/rules/),
including which are enabled by the `recommended` preset and which are auto-fixable.

## Documentation

For detailed rule options and configuration,
please visit our [documentation](https://rotki.github.io/eslint-plugin).

<details>
<summary><h2>Testing Rules with Rotki</h2></summary>

To test rules against the real rotki codebase and benchmark performance:

### Setup

1. Build the plugin and pack it into a tarball with a name you have not used before (pnpm reuses a
   tarball it has already seen under the same name):

```bash
pnpm run build
pnpm pack --out "$PWD/../rotki-eslint-plugin-%v-$(date +%s).tgz"
```

2. In the rotki frontend, point the `@rotki/eslint-plugin` entry in the `catalog:` section of
   `frontend/pnpm-workspace.yaml` at the tarball, then install. `@rotki/eslint-config` takes the plugin as a
   peer dependency, so it uses this copy too. The path is relative to `frontend/`; the commands assume
   rotki is cloned next to this repository:

```yaml
catalog:
  # ...other entries
  '@rotki/eslint-plugin': file:../../rotki-eslint-plugin-1.10.1-1795790266.tgz
```

```bash
cd ../rotki/frontend
pnpm install
pnpm run lint
```

3. Pack again under a new name after each change. When you are done, restore `pnpm-workspace.yaml` and
   run `pnpm install` to restore the lockfile. Do not commit the tarball path.

### Benchmarking

Create minimal ESLint configs that isolate individual rules, then time them against all locale files:

```bash
# Intlify rule
time pnpm exec eslint -c bench-intlify.config.js 'app/src/locales/*.json'

# Rotki rule
time pnpm exec eslint -c bench-rotki.config.js 'app/src/locales/*.json'
```

### Benchmark Results (rotki frontend, 7 locale files, ~1.1MB total)

| Rule                               | Average Time |
| ---------------------------------- | ------------ |
| `@intlify/vue-i18n/no-unused-keys` | ~71s         |
| `@rotki/no-unused-i18n-keys`       | ~5s          |

The rotki rule is ~14x faster due to file-level caching, early bail-out on files without i18n calls, and avoiding the `vue-i18n` settings/localeDir resolution overhead.

</details>

## Contributing

Contributions are welcome!
Please read our [Contributing Guide](./CONTRIBUTING.md) before submitting a Pull Request.
The guide includes detailed information about:

- Project prerequisites
- Development setup
- Commit message conventions
- Code style and linting
- Pull request process

## License

[AGPL-3.0](./LICENSE.md) License &copy; 2023- [Rotki Solutions GmbH](https://github.com/rotki)
