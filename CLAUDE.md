# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server (http://localhost:5173)
npm run build        # Type-check and build for production (outputs to dist/)
npm run preview      # Preview production build locally
npm run lint         # Run ESLint
npm run lint:fix     # Run ESLint with auto-fix
npm run format       # Format all files with Prettier
npm run format:check # Check formatting without writing
```

No test suite is configured yet.

## Architecture

This is a frontend-only React 19 + TypeScript SPA built with Vite 8. Currently at the boilerplate stage — `src/App.tsx` is the root component and the main place to build out the job tracking UI.

**Stack:** React 19, TypeScript 5.9 (strict mode), Vite 8, CSS stylesheets
**Linting/Formatting:** ESLint with typescript-eslint + Prettier (integrated via eslint-plugin-prettier)
**No backend or routing library is set up yet.**

TypeScript is configured with `noUnusedLocals` and `noUnusedParameters` — the build will fail if unused variables are left in.
