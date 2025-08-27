---
created: 2025-08-27T03:34:12Z
last_updated: 2025-08-27T03:34:12Z
version: 1.0
author: Claude Code PM System
---

# System Patterns

## Architectural Patterns

### Full-Stack Architecture
- **Pattern**: Server-Side Rendering (SSR) with hydration
- **Implementation**: React Router v7 handles both server and client rendering
- **Benefits**: SEO-friendly, faster initial page loads, progressive enhancement
- **Trade-offs**: Increased complexity, server requirements

### File-Based Routing
- **Pattern**: Configuration-driven routing system
- **Implementation**: Routes defined in `app/routes.ts`, components in `app/routes/`
- **Benefits**: Explicit route management, type safety, easy navigation
- **Convention**: One route per file with automatic type generation

## Design Patterns

### Component Architecture
```typescript
// Root Layout Pattern
export function Layout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <head>{/* Meta, Links, etc. */}</head>
      <body>
        {children}
        <Scripts />
      </body>
    </html>
  );
}

// Route Component Pattern
export function meta({}: Route.MetaArgs) {
  return [{ title: "Page Title" }];
}

export default function RouteComponent() {
  return <div>Content</div>;
}
```

### Error Handling Pattern
```typescript
// Centralized Error Boundary
export function ErrorBoundary({ error }: Route.ErrorBoundaryProps) {
  // Handle different error types
  // Provide fallback UI
  // Show debug info in development
}
```

## Data Flow Patterns

### Type-First Development
- **Pattern**: TypeScript-first with automatic type generation
- **Implementation**: Route types generated from file structure
- **Benefits**: Compile-time safety, better developer experience
- **Usage**: `Route.MetaArgs`, `Route.LoaderArgs`, `Route.ActionArgs`

### Server-Client Hydration
- **Pattern**: Universal rendering with client-side takeover
- **Server Phase**: Generate HTML with data on server
- **Client Phase**: Hydrate DOM and enable interactivity
- **State Management**: Shared between server and client contexts

## Styling Patterns

### Utility-First CSS
- **Pattern**: Tailwind CSS with component co-location
- **Implementation**: Classes applied directly to JSX elements
- **Organization**: Global styles in `app.css`, component styles inline
- **Theme System**: CSS custom properties with theme variants

### Asset Co-location
- **Pattern**: Assets stored with related components
- **Example**: `welcome/logo-dark.svg` alongside `welcome.tsx`
- **Benefits**: Better maintainability, clear relationships
- **Build**: Vite handles asset optimization and imports

## Configuration Patterns

### Layered Configuration
```typescript
// Framework Configuration
// react-router.config.ts - React Router settings
// vite.config.ts - Build tool configuration  
// tsconfig.json - TypeScript compiler options
```

### Plugin Architecture
- **Vite Plugins**: Composable build pipeline
- **Tailwind Plugin**: CSS framework integration
- **TypeScript Paths**: Module resolution enhancement

## Development Patterns

### Hot Module Replacement (HMR)
- **Pattern**: Real-time code updates without full page refresh
- **Scope**: Components, styles, and some configuration changes
- **Preservation**: Component state maintained during updates
- **Fallback**: Full page refresh for breaking changes

### Build-Time Optimization
- **Pattern**: Static analysis and code transformation
- **Tree Shaking**: Remove unused code automatically
- **Route Splitting**: Separate bundles per route
- **Asset Optimization**: Images, fonts, and CSS processing

## Error Handling Patterns

### Progressive Error Boundaries
```typescript
// Route-level error handling
export function ErrorBoundary({ error }) {
  // Specific error UI for this route
}

// Global error handling in root.tsx
// Fallback for uncaught errors
```

### Development vs Production
- **Development**: Stack traces, detailed error messages
- **Production**: User-friendly messages, error logging
- **Bot Detection**: Different handling for search engines

## Code Organization Patterns

### Feature Co-location
- **Pattern**: Group related files by feature/route
- **Structure**: Components, assets, and styles together
- **Example**: `welcome/` directory contains component and logos
- **Scalability**: Easy to extract features into separate packages

### Separation of Concerns
- **Presentation**: React components for UI
- **Data**: Route loaders and actions for data fetching
- **Styling**: Tailwind for visual design
- **Logic**: TypeScript for business logic

## Performance Patterns

### Lazy Loading
- **Route-Based**: Automatic code splitting by React Router
- **Component-Based**: Dynamic imports for heavy components
- **Asset Loading**: Progressive image loading strategies

### Caching Strategy
- **Static Assets**: Long-term caching with content hashing
- **Dynamic Content**: Server-side caching of rendered pages
- **Development**: Hot reload without losing application state

## Security Patterns

### Content Security
- **Server-Side Rendering**: Prevents many XSS vulnerabilities
- **Type Safety**: Reduces runtime errors and edge cases  
- **Build-Time Validation**: Catch issues before deployment

### Bot Detection
- **SSR Optimization**: Different rendering for search engines
- **User Agent Analysis**: Using `isbot` library for detection
- **Performance**: Optimized rendering based on client type