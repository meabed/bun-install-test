# GitHub Workflows for Bun Package Installation

This repository contains five GitHub workflows that test installing packages using Bun on different operating systems and Git versions.

## Workflows

### 1. Add Packages on Linux (`add-packages-linux.yml`)
- **Platform**: Ubuntu (latest)
- **Purpose**: Tests individual package installation on Linux

### 2. Add Packages on macOS (`add-packages-macos.yml`)
- **Platform**: macOS (latest)
- **Purpose**: Tests individual package installation on macOS

### 3. Add Packages on macOS 26 (`add-packages-macos-26.yml`)
- **Platform**: macOS 26 (Tahoe)
- **Purpose**: Tests individual package installation on macOS 26 specifically

### 4. Add Packages on macOS with Latest Git (`add-packages-macos-brew-git.yml`)
- **Platform**: macOS (latest) with Homebrew Git
- **Purpose**: Tests package installation with latest Git version via Homebrew

### 5. Add Packages on Linux with Latest Git (`add-packages-linux-ppa-git.yml`)
- **Platform**: Ubuntu (latest) with PPA Git
- **Purpose**: Tests package installation with latest Git version via PPA

## What Each Workflow Does

1. **Checkout code**: Gets the latest version of the repository
2. **Setup Bun**: Installs the latest version of Bun
3. **Initialize package.json**: Creates a package.json file if it doesn't exist
4. **Add packages individually**: Installs each package using `bun add` with the exact specifications from the original configuration and robust error handling:
   - Each package addition step includes:
     - 🚀 Clear logging of the installation attempt
     - ✅ Success confirmation when package is added
     - 📦 Version information display after installation
     - ❌ Failure notice with continuation to next package
     - `continue-on-error: true` ensures workflow continues even if individual packages fail
   - Packages installed with exact specifications:
     - `dayjs`: `git+https://github.com/iamkun/dayjs.git`
     - `lodash`: `git+ssh://github.com/lodash/lodash.git#4.17.21`
     - `moment`: `git@github.com:moment/moment.git`
     - `zod`: `github:colinhacks/zod`
     - `react`: `https://registry.npmjs.org/react/-/react-18.2.0.tgz`
     - `bun-types`: `npm:@types/bun`
5. **Display results**: Shows the final package.json and installed packages
6. **Generate Installation Summary**: Creates a comprehensive GitHub Actions summary showing:
   - ✅ Successfully installed packages with their source
   - ❌ Failed installations
   - 📋 Complete final package.json content

## Triggers

The workflows run on:
- Push to main/master branches
- Pull requests to main/master branches
- Manual dispatch (can be triggered manually from GitHub Actions tab)

## Package Sources and Versions Tested

The workflows test various package installation methods with their latest versions:

### Package Sources and Exact Specifications:

The workflows test various package installation methods with the exact specifications from the original configuration:

#### Git Sources:
- **dayjs**: `git+https://github.com/iamkun/dayjs.git`
- **lodash**: `git+ssh://github.com/lodash/lodash.git#4.17.21`
- **moment**: `git@github.com:moment/moment.git`
- **zod**: `github:colinhacks/zod`

#### NPM Registry:
- **react**: `https://registry.npmjs.org/react/-/react-18.2.0.tgz` (npm tarball)
- **bun-types**: `npm:@types/bun` (npm registry)

#### Installation Method Testing:
- **Git HTTPS**: Tests direct git repository installation
- **Git SSH**: Tests SSH-based git installation with specific commit/branch
- **Git GitHub**: Tests GitHub shorthand syntax
- **GitHub shorthand**: Tests `github:user/repo` syntax
- **npm tarball**: Tests direct tarball installation from npm registry
- **npm registry**: Tests scoped package installation via npm registry

#### GitHub Actions Summary:
Each workflow generates a comprehensive summary that includes:
- ✅ List of successfully installed packages with their installation method
- ❌ List of failed installations with clear failure indication
- 📋 Complete package.json content after all installations
- Clear visibility into which packages worked and which didn't

#### Platform-Specific Testing:
- **Linux**: Tests package installation on Ubuntu with standard Git
- **macOS Latest**: Tests package installation on the latest stable macOS version with standard Git
- **macOS 26**: Tests package installation specifically on macOS 26 (Tahoe) for version-specific compatibility
- **macOS Latest + Homebrew Git**: Tests package installation with latest Git from Homebrew
- **Linux + PPA Git**: Tests package installation with latest Git from PPA repository

#### Git Version Testing:
The workflows include two variants with upgraded Git versions to test compatibility with the latest Git features:
- **macOS**: Uses `brew install git` to get the latest Git version
- **Linux**: Uses PPA repository (`ppa:git-core/ppa`) to get the latest Git version
- **Standard versions**: Use system-default Git versions for baseline comparison