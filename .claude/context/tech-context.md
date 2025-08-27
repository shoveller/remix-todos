---
created: 2025-08-27T03:34:12Z
last_updated: 2025-08-27T03:34:12Z
version: 1.0
author: Claude Code PM System
---

# Technology Context

## Core Technologies

### Framework Stack
- **React Router v7.7.1** - Full-stack framework with SSR
  - Server-side rendering enabled
  - File-based routing configuration
  - Automatic type generation
  - Data loading and mutations support

### Runtime & Language
- **Node.js** - Server runtime (version specified in development)
- **TypeScript 5.8.3** - Type-safe JavaScript with strict configuration
- **React 19.1.0** - UI library (latest stable)
- **React DOM 19.1.0** - DOM rendering

### Build & Development Tools
- **Vite 6.3.3** - Build tool and development server
  - Hot Module Replacement (HMR)
  - Asset bundling and optimization
  - TypeScript support built-in
- **pnpm 10.12.4** - Fast, disk-efficient package manager

### Styling & UI
- **Tailwind CSS v4.1.4** - Utility-first CSS framework
  - Vite plugin integration (`@tailwindcss/vite@4.1.4`)
  - Modern CSS with native nesting
- **Google Fonts Integration** - Inter font family
- **CSS Architecture** - Utility-first with component organization

## Dependencies Analysis

### Production Dependencies
```json
{
  "@react-router/node": "^7.7.1",      // Node.js server adapter
  "@react-router/serve": "^7.7.1",     // Production server
  "isbot": "^5.1.27",                  // Bot detection for SSR
  "react": "^19.1.0",                  // Core React library
  "react-dom": "^19.1.0",              // DOM renderer
  "react-router": "^7.7.1"             // Client-side router
}
```

### Development Dependencies
```json
{
  "@react-router/dev": "^7.7.1",       // Development tools
  "@tailwindcss/vite": "^4.1.4",       // Tailwind Vite plugin
  "@types/node": "^20",                // Node.js types
  "@types/react": "^19.1.2",           // React types
  "@types/react-dom": "^19.1.2",       // React DOM types
  "tailwindcss": "^4.1.4",             // CSS framework
  "typescript": "^5.8.3",              // TypeScript compiler
  "vite": "^6.3.3",                    // Build tool
  "vite-tsconfig-paths": "^5.1.4"      // TypeScript path resolution
}
```

## Configuration Details

### TypeScript Configuration
- **Target**: ES2022
- **Module System**: ES2022 with bundler resolution
- **JSX**: react-jsx (automatic runtime)
- **Strict Mode**: Enabled with comprehensive type checking
- **Path Mapping**: `~/*` → `./app/*`

### Build Configuration
- **Development Server**: Vite with HMR on port 5173
- **Production Build**: Static assets + SSR server code
- **Asset Optimization**: Automatic via Vite
- **TypeScript Integration**: Native Vite support

### React Router Configuration
- **SSR**: Enabled (server-side rendering)
- **Type Generation**: Automatic route type inference
- **File-based Routes**: Configured in `app/routes.ts`

## Development Environment

### Package Manager Features
- **pnpm Workspaces**: Not currently configured
- **Lock File**: `pnpm-lock.yaml` for reproducible installs
- **Node Modules**: Efficient disk usage with hard linking

### Development Tools Integration
- **Hot Module Replacement**: Full page refresh and component updates
- **TypeScript Checking**: Real-time via development server
- **Path Resolution**: Configured for app directory shortcuts

## Deployment Technologies

### Container Support
- **Docker**: Dockerfile included for containerized deployment
- **Node.js Server**: Production-ready built-in server
- **Static Assets**: Separate client/server build outputs

### Supported Platforms
- AWS ECS, Google Cloud Run, Azure Container Apps
- Digital Ocean App Platform, Fly.io, Railway
- Any Docker-compatible hosting provider

## Version Management

### Framework Versions
- All React Router packages aligned at v7.7.1
- React ecosystem on v19.x (latest stable)
- TypeScript on 5.x series (mature, stable)

### Dependency Strategy
- **Semantic Versioning**: Using caret ranges (^) for flexibility
- **Type Dependencies**: Aligned with runtime versions
- **Build Tools**: Latest stable versions for performance

## Performance Considerations

### Build Optimization
- **Tree Shaking**: Enabled via ES modules
- **Code Splitting**: Automatic route-based splitting
- **Asset Optimization**: Images, CSS, JS minification

### Runtime Performance
- **Server-Side Rendering**: Faster initial page loads
- **Hydration**: Seamless client-side takeover
- **Hot Module Replacement**: Faster development cycles