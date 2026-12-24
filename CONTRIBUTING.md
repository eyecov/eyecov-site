# Contributing

EyeCov Site is small on purpose. Keep changes focused.

## Local Setup

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
PLAYWRIGHT_BROWSERS_PATH=0 npx playwright install chromium --only-shell
composer run dev
```

## Before Opening A PR

Run the same checks CI runs:

```bash
composer test
npm run build
composer pest:browser
```

Use the smallest relevant test while working. Run the full set before handing the work over.

## Updating dependencies

- Keep Playwright on 1.65.x until Pest can keep the server running with 1.66.1. Run both browser tests after changing it.
- Test Rector and PHPStan together. The shared coding style uses sets removed in Rector 2.9. Rector 2.8.5 fails on `TypeAliasTagValueNode::$templateTypes` with PHPStan 2.4.1.

## Pull Requests

- Keep one concern per PR.
- Update `README.md` or `CHANGELOG.md` when behavior, setup, or release notes change.
- Do not add generated assets, local env files, deploy config, screenshots, or editor state.
- Follow the existing Blade, Laravel, Tailwind, and Pest conventions before adding new patterns.

## Agent Docs

`AGENTS.md` is the canonical repo guide for coding agents. Do not add duplicate `CLAUDE.md`, `GEMINI.md`, or tool-specific instruction files.
