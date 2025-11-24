# GitHub Workflows for Bun Package Installation

This repository contains two GitHub workflows that test installing packages using Bun on different operating systems.

## Workflows

### 1. Add Packages on Linux (`add-packages-linux.yml`)
- **Platform**: Ubuntu (latest)
- **Purpose**: Tests individual package installation on Linux

### 2. Add Packages on macOS (`add-packages-macos.yml`)
- **Platform**: macOS (latest)
- **Purpose**: Tests individual package installation on macOS

## What Each Workflow Does

1. **Checkout code**: Gets the latest version of the repository
2. **Setup Bun**: Installs the latest version of Bun
3. **Initialize package.json**: Creates a package.json file if it doesn't exist
4. **Add packages individually**: Installs each package using `bun add` with latest versions and robust error handling:
   - Each package addition step includes:
     - 🚀 Clear logging of the installation attempt
     - ✅ Success confirmation when package is added
     - 📦 Version information display after installation
     - ❌ Failure notice with continuation to next package
     - `continue-on-error: true` ensures workflow continues even if individual packages fail
   - Packages installed:
     - `dayjs` from git HTTPS (latest from main branch)
     - `lodash` from git+ssh (4.17.21)
     - `moment` from git@github (2.30.1)
     - `zod` from github shorthand (4.1.12)
     - `react` from npm registry (19.2.0)
     - `bun-types` from npm registry (1.3.2)
5. **Display results**: Shows the final package.json and installed packages

## Triggers

The workflows run on:
- Push to main/master branches
- Pull requests to main/master branches
- Manual dispatch (can be triggered manually from GitHub Actions tab)

## Package Sources and Versions Tested

The workflows test various package installation methods with their latest versions:

### Git Sources:
- **dayjs**: `git+https://github.com/iamkun/dayjs.git` (latest from main branch)
- **lodash**: `git+ssh://github.com/lodash/lodash.git#4.17.21` (4.17.21 - latest stable)
- **moment**: `git@github.com:moment/moment.git` (2.30.1)
- **zod**: `github:colinhacks/zod` (4.1.12)

### NPM Registry:
- **react**: `19.2.0` (latest stable version)
- **bun-types**: `npm:@types/bun@1.3.2` (latest TypeScript definitions)

### Note on Package Versions:
- **lodash**: 4.17.21 remains the latest stable version (legacy but still maintained)
- **react**: Now using version 19.2.0 instead of the older 18.2.0 tarball
- **zod**: Using the latest v4.x release for improved performance and TypeScript support
- **dayjs**: Installing directly from git to get the absolute latest commits
- **moment**: Still actively maintained, now at version 2.30.1