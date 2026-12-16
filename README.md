# Workflows

Github Actions used in projects of the WordPress team.

- PHPStan
- Dependabot (auto-merge)
- Markdown Lint
  - Requires `.markdownlint.yml` in project root!
- PHP CS Fixer
- Composer lock differance
- NPM lock differance
- Cookiescan

## Usage

1. Create an `.github/workflows/` dir in your project root
2. Make a file workflow file with `.yml` suffix, in this example we wil use `phpstan.yml`
3. Add the syntax below:
    ```yaml
    name: PHPStan
    
    on:
        pull_request:
            paths:
                - '**.php'
                - 'phpstan.neon.dist'
                - '.github/workflows/phpstan.yml'
    
    jobs:
      phpstan:
        uses: yardinternet/workflows/.github/workflows/phpstan.yml@main
        secrets: inherit
    ```
   We reference the work flow in `uses` with the following schema: `{owner}/{repo}/.github/workflows/{filename}@{ref}`.
   Also make sure to pass on the secrets: `secrets: inherit`.
   
### run-laravel-testbench-tests.yml

When calling the `run-laravel-testbench-tests.yml` workflow one can use `with` to pass version settings.

```yaml

jobs:
  test:
    uses: yardinternet/workflows/.github/workflows/run-laravel-testbench-tests.yml@main
    with:
      php-versions: '["8.2"]'
      laravel-versions: '["10.*"]'
      testbench-versions: '["8.*"]'
    secrets: inherit
```

### run-pest-tests.yml

This alternative test runner can be used in packages that are not Laravel-based. When calling the `run-pest-tests.yml` workflow one can use `with` to pass version settings.

```yaml

jobs:
  test:
    uses: yardinternet/workflows/.github/workflows/run-pest-tests.yml@main
    with:
      php-versions: '["8.2"]'
    secrets: inherit
```

### cookie-scan.yml

Scans the production sites of a repository in a real browser and commits what it finds to `cookie-scans/` in the main theme (`sage` or `theme-fusion`), through a pull request that merges itself. The plugin [yard-cookie-banner](https://github.com/yardinternet/plugin-yard-cookie-banner) reads those files. List every production URL, subsites included.

```yaml
name: Cookiescan

on:
  workflow_dispatch:

jobs:
  cookie-scan:
    uses: yardinternet/workflows/.github/workflows/cookie-scan.yml@main
    with:
      sites: |
        https://www.example.nl
        https://www.example.nl/subsite
    secrets:
      YARD_BOT_PAT: ${{ secrets.YARD_BOT_PAT }}
      GPG_PRIVATE_KEY: ${{ secrets.GPG_PRIVATE_KEY }}
      GPG_PASSPHRASE: ${{ secrets.GPG_PASSPHRASE }}
```

Pass these three secrets by name and not with `secrets: inherit`, which gives the workflow every secret of the repository. The job that opens the sites gets none of them.

Use `exclude` to skip pages by a piece of text in their URL, one per line (`/afdeling/`).

Set `auto-merge: false` to leave the pull request open, for example for the first run on a site. A later scan that finds no difference any more closes that pull request. A merged pull request starts the deploy of the site. The run goes red when a site could not be scanned well; its file then stays as it was.

## About us

[![banner](https://raw.githubusercontent.com/yardinternet/.github/refs/heads/main/profile/assets/small-banner-github.svg)](https://www.yard.nl/werken-bij/)
