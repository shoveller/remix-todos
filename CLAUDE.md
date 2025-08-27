# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Package Manager

- Use `pnpm` as the package manager (configured in package.json)
- Lock file: `pnpm-lock.yaml`

## Development Commands

**Development server:**
```bash
pnpm dev
```
Starts development server with HMR at `http://localhost:5173`

**Build:**
```bash
pnpm build
```
Creates production build in `build/` directory

**Production server:**
```bash
pnpm start
```
Serves the production build

**Type checking:**
```bash
pnpm typecheck
```
Runs React Router type generation and TypeScript compiler

## Architecture

This is a **React Router v7** application with server-side rendering:

### Project Structure
- `app/` - Application code
  - `root.tsx` - Root layout component with HTML structure and error boundary
  - `routes.ts` - Route configuration (currently just index route)
  - `routes/` - Route components
  - `welcome/` - Welcome page components and assets
- `react-router.config.ts` - React Router configuration (SSR enabled)
- `vite.config.ts` - Vite build configuration

### Key Technologies
- **React Router v7** - Full-stack framework with SSR
- **Vite** - Build tool and dev server
- **TypeScript** - Type safety throughout
- **Tailwind CSS v4** - Styling framework
- **pnpm** - Package manager

### Route System
Routes are defined in `app/routes.ts` using React Router's file-based routing configuration. Currently has a single index route pointing to `routes/home.tsx`.

### Type Generation
React Router generates TypeScript types automatically for routes. Run `pnpm typecheck` to regenerate types after route changes.

### Styling
- Uses Tailwind CSS v4 with Vite plugin
- Global styles in `app/app.css`
- Configured with Inter font from Google Fonts

### Deployment
- Docker support with included Dockerfile
- Builds to `build/client/` (static assets) and `build/server/` (SSR code)
- Can deploy to any Docker-compatible platform
