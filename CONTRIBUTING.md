# Contributing

## Setup and checks

Use Node.js 22 and the pnpm version pinned in [package.json](./package.json).

```sh
pnpm install
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
```

Run the relevant workspace's tests and build when changing its code. Use `pnpm format` and `pnpm lint:fix` to apply available fixes, then review the changes.

## Workspace conventions

- Applications belong in `apps/` and reusable packages in `packages/` when needed.
- Declare dependencies and scripts in the workspace that uses them.
- Extend `tsconfig.base.json` for TypeScript projects and keep strict type checking enabled.
- Place tests in `tests/`, mirroring the `source/` directory structure.
- Use descriptive names, type-only imports where appropriate, and explicit public return types.
- Keep imports grouped by built-in modules, external packages, workspace imports, and relative imports.
- Use Prettier for formatting and Oxlint for code quality. Avoid duplicating formatting rules in lint configuration.
- Avoid committing secrets, generated output, and dependencies.

## Commits

Use Conventional Commits, such as `feat: add input validation` or `fix: handle empty input`. Keep commits focused. Husky runs formatting and linting on staged files, validates commit messages, and type-checks before pushing.
