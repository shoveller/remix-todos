---
created: 2025-08-27T03:34:12Z
last_updated: 2025-08-27T03:34:12Z
version: 1.0
author: Claude Code PM System
---

# Project Structure

## Directory Organization

### Root Level
```
remix-todos/
├── .claude/              # Claude Code configuration and context
├── app/                  # Main application code
├── ccpm/                 # Claude Code Project Management
├── node_modules/         # Node.js dependencies (pnpm)
├── public/               # Static assets
├── build/                # Production build output (generated)
├── .react-router/        # React Router generated files
├── CLAUDE.md             # Claude Code project guidance
├── Dockerfile            # Container deployment
├── README.md             # Project documentation
├── package.json          # Node.js project configuration
├── pnpm-lock.yaml        # pnpm lock file
├── react-router.config.ts # React Router configuration
├── tsconfig.json         # TypeScript configuration
└── vite.config.ts        # Vite build configuration
```

### Application Structure (`app/`)
```
app/
├── app.css               # Global styles and Tailwind imports
├── root.tsx              # Root layout component with HTML structure
├── routes.ts             # Route configuration file
├── routes/               # Route components
│   └── home.tsx          # Homepage route component
└── welcome/              # Welcome page components
    ├── logo-dark.svg     # Dark theme logo
    ├── logo-light.svg    # Light theme logo
    └── welcome.tsx       # Welcome component
```

### Static Assets (`public/`)
```
public/
└── favicon.ico           # Site favicon
```

## File Naming Patterns

### React Components
- **Route components**: `routes/[route-name].tsx`
- **Feature components**: `[feature]/[component].tsx`
- **Layout components**: `root.tsx` for main layout
- **Component files**: PascalCase naming (`Welcome.tsx`)

### Configuration Files
- **Framework config**: `[framework].config.ts` (e.g., `react-router.config.ts`)
- **Build tools**: `[tool].config.ts` (e.g., `vite.config.ts`)
- **TypeScript**: `tsconfig.json`

### Static Assets
- **Images**: `.svg`, `.png`, `.jpg` in appropriate directories
- **Icons**: Descriptive names with theme variants (`logo-dark.svg`)

## Module Organization

### Route System
- **Configuration**: Centralized in `app/routes.ts`
- **Components**: Individual files in `app/routes/`
- **Type Generation**: Automatic via React Router (`+types/` directories)

### Styling Organization
- **Global styles**: `app/app.css`
- **Component styles**: Inline Tailwind classes
- **Theme assets**: Organized by feature (`welcome/`)

### Asset Management
- **Static files**: `public/` directory for direct serving
- **Component assets**: Co-located with components
- **Build optimization**: Handled automatically by Vite

## Import Patterns

### Path Aliases
- `~/*` maps to `./app/*` (configured in `tsconfig.json`)
- Relative imports for local components
- Absolute imports for shared utilities

### Dependency Structure
- **Framework**: React Router v7 as primary framework
- **Build**: Vite for bundling and development
- **Styling**: Tailwind CSS v4 with Vite plugin
- **Type Safety**: TypeScript throughout

## Generated Directories

### Build Artifacts
- `build/client/` - Client-side static assets
- `build/server/` - Server-side rendering code
- `.react-router/types/` - Generated TypeScript types

### Development Files
- `node_modules/` - Package dependencies
- `.vite/` - Vite cache (if present)

## Key Architectural Decisions

1. **File-based routing** via React Router configuration
2. **Co-location** of related assets with components  
3. **TypeScript-first** approach with strict configuration
4. **Server-side rendering** enabled by default
5. **Modern build tooling** with Vite and pnpm