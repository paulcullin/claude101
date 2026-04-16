# claude101

A learning project for getting familiar with Claude Code and a JavaScript/TypeScript development workflow.

## Stack

- **Runtime**: Node.js (LTS)
- **Language**: TypeScript
- **Framework**: Express
- **Dev environment**: VS Code devcontainer (Node.js & TypeScript image)

## Project structure

```
src/
  index.ts      # Express server entry point
  routes/       # Route handlers
  public/       # Static assets
```

## Common commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server with hot reload (ts-node-dev)
npm run build     # Compile TypeScript to dist/
npm start         # Run compiled output
npm test          # Run tests
npm run typecheck # Type-check without emitting
```

## Dev server

Runs on **http://localhost:3000** by default. The devcontainer forwards this port automatically.

## Workflow

- Feature branches off `main`, PRs to merge back
- CI runs typecheck + tests on every push
- Dependabot keeps devcontainer and npm dependencies up to date
