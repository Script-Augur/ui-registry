# Script-Augur UI Registry

Public [shadcn GitHub registry](https://ui.shadcn.com/docs/registry/github) for Script-Augur apps. **Base UI** primitives.

## Install items

```bash
pnpm dlx shadcn@latest add Script-Augur/ui-registry/button
pnpm dlx shadcn@latest add Script-Augur/ui-registry/switch-on
pnpm dlx shadcn@latest add Script-Augur/ui-registry/project-conventions
```

`project-conventions` writes to `docs/script-augur/AGENTS.md` and `.cursor/rules/*` so it does not overwrite a large root `AGENTS.md`. Merge the VS Code fragment from `.vscode/settings.script-augur.json` into your settings as needed.

## Validate

```bash
pnpm dlx shadcn@latest registry validate
```

## Boundary

UI and conventions live here (copy-once, mutable). Vite plugins / eslint / prettier / tsconfig live in [`Script-Augur/packages`](https://github.com/Script-Augur/packages).
