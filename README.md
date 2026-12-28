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

```sh
nvm install
nvm use
corepack npm ci
corepack npm test
```

Install scripts for dependencies require an explicit decision in `package.json` under `allowScripts`. Run `corepack npm install-scripts ls` to review pending scripts. Deny unnecessary scripts and approve only reviewed, exact package versions.
