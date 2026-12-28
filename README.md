[![test](https://github.com/ts-templates/node22/actions/workflows/test.yml/badge.svg)](https://github.com/ts-templates/node22/actions/workflows/test.yml)

# @ts-templates/node22

Template for TypeScript project using Node.js v22

## ✨ Features

- Test by [Node.js's test runner](https://nodejs.org/docs/latest-v22.x/api/test.html)
  - Run on Pull request by GitHub Actions
- Manage Node.js version by [nvm](https://github.com/nvm-sh/nvm)
- Manage dependency updates by [Renovate](https://renovatebot.com/)

## 📖 Usage

1. [Create repository](https://github.com/ts-templates/node22/generate) using template
2. Replace provisional string with actual string
    - `https://github.com/ts-templates/node22` => your repository URL
    - `@ts-templates/node22` => your package name
    - `Template for TypeScript project using Node.js v22` => your package description
3. Implement `src/main.ts`

## Local development

Use Corepack to run the npm version pinned in `package.json`. CI uses [setup-npm](https://github.com/munierujp/setup-npm) to install the same version.

Keep Node.js and `@types/node` on the same minor release. Node.js 22.20 supports npm 11 and setup-npm v2. Upgrading to npm 12 and setup-npm v3 requires Node.js 22.22.2 or later in the 22.x line.

```sh
nvm install
nvm use
corepack npm ci
corepack npm test
```

Install scripts for dependencies require an explicit decision in `package.json` under `allowScripts`. Run `corepack npm approve-scripts --allow-scripts-pending` to review pending scripts. Deny unnecessary scripts and approve only reviewed, exact package versions.
