# Bâti - Next-Generation Scaffolder Architecture and Implementation Guide

## Project Overview

**Bâti** is a sophisticated, next-generation scaffolder designed to create fully-functional web applications with user-selected tools and frameworks. Built around the Vike framework, it represents a modern approach to project bootstrapping that emphasizes flexibility, type safety, and maintainability.

### Core Philosophy
- **Modular by Design**: Each feature is an independent, composable boilerplate
- **Type-Safe**: Full TypeScript integration with strict typing across all components
- **Vite Ecosystem**: Leverages the modern Vite build tool ecosystem
- **Community-Driven**: Open architecture supporting community contributions
- **Always Up-to-Date**: Automated testing ensures compatibility and currency

## Architecture Overview

### Monorepo Structure
```
bati/
├── packages/           # Core functionality packages
│   ├── cli/           # Command-line interface
│   ├── core/          # Shared utilities and types
│   ├── build/         # File transformation engine
│   ├── features/      # Feature definition and rules
│   ├── compile/       # TypeScript compilation system
│   └── tests/         # Testing infrastructure
├── boilerplates/      # Feature templates (40+ available)
│   ├── react/         # React UI framework
│   ├── vue/           # Vue UI framework
│   ├── solid/         # SolidJS UI framework
│   ├── drizzle/       # Drizzle ORM
│   ├── prisma/        # Prisma ORM
│   ├── auth0/         # Auth0 authentication
│   ├── vercel/        # Vercel deployment
│   └── ...           # 35+ additional features
├── website/           # Interactive web interface
└── docs/             # Documentation and assets
```

### Technology Stack

**Core Runtime**
- **Node.js 20+**: Minimum runtime requirement
- **TypeScript 5.8+**: Strict typing throughout
- **pnpm**: Package management and workspace coordination
- **Turbo**: Monorepo build orchestration

**Build & Development**
- **Vike**: Core framework for all generated projects
- **Vite 6+**: Build tool and development server
- **ESBuild**: TypeScript compilation and bundling
- **Magicast**: AST manipulation for code transformation

**Architecture & Tooling**
- **Sift**: Query engine for feature selection logic
- **Citty**: CLI framework for command handling
- **Inquirer**: Interactive CLI prompts
- **Colorette**: Terminal styling

## Core Concepts

### 1. Boilerplate System

Each boilerplate represents a feature or tool that can be added to generated projects:

```typescript
// boilerplate package.json structure
{
  "name": "@batijs/react",
  "bati": {
    "if": { "flag": "react" }  // Sift-based condition
  },
  "exports": { /* type definitions */ }
}
```

**Boilerplate Anatomy:**
- `files/` - Template files copied to target project
- `hooks/` - Post-generation hooks (optional)
- `package.json` - Metadata and conditions
- `tsconfig.json` - TypeScript configuration

### 2. File Transformation System

**Static Files**: Copied directly with conditional compilation comments
```typescript
// Example: vite.config.ts
export default defineConfig({
  plugins: [
    vike(),
    //# BATI.has("react")
    react(),
    //# BATI.has("vue")
    vue(),
  ]
});
```

**Dynamic Files**: TypeScript transformers for complex modifications
```typescript
// Example: $vite.config.ts.ts
import { addVitePlugin, loadAsMagicast } from "@batijs/core";

export default async function getViteConfig(props: TransformerProps) {
  const mod = await loadAsMagicast(props);
  
  addVitePlugin(mod, {
    from: "@vitejs/plugin-react",
    constructor: "react",
  });
  
  return mod.generate().code;
}
```

**File Naming Conventions:**
- `$filename.ext.ts` → Transformer outputs `filename.ext`
- `!$filename` → High priority (overrides other files)
- `@@filename` → Cross-boilerplate imports

### 3. Feature Selection & Rules

**Feature Definition:**
```typescript
{
  category: "UI Framework",
  label: "React",
  flag: "react",
  url: "https://react.dev",
  spectrum: "beaten_path", // or "bleeding_edge"
  dependsOn: ["vike"],
  incompatibleWith: ["vue", "solid"]
}
```

**Rule System**: Validates feature combinations and provides user feedback
- Info messages for helpful tips
- Warning messages for suboptimal combinations  
- Error messages for incompatible features

### 4. AST Transformation Pipeline

**Core Utilities:**
```typescript
// Package.json manipulation
const pkg = await loadPackageJson(props)
  .addDependencies(["react", "react-dom"])
  .addScripts({ "dev": "vike dev" });

// Vite config manipulation
const mod = await loadAsMagicast(props);
addVitePlugin(mod, { from: "plugin-name", constructor: "pluginName" });

// Markdown manipulation
const readme = await loadMarkdown(props);
readme.addSection("## Setup", "Instructions...");
```

## Implementation Patterns

### Cross-Boilerplate Imports
Boilerplates can share code through special imports:
```typescript
// Import from another boilerplate
import { ServerType } from "@batijs/shared-server/types";
// Becomes relative import: "./shared-server/types"
```

### Conditional Compilation
Template syntax for feature-based inclusion:
```typescript
//# BATI.has("react")
import React from "react";

//# BATI.has("vue") || BATI.has("solid")  
import { createApp } from "framework";

//# BATI.hasDatabase
const db = initDatabase();
```

### Priority System
Files processed in order:
1. `enforce: "pre"` boilerplates
2. Regular boilerplates (alphabetical)
3. `enforce: "post"` boilerplates
4. `!` prefixed files override others

### Type Safety
- All boilerplates export TypeScript definitions
- Cross-references maintained through `typesVersions`
- AST transformations preserve type information
- Runtime validation with comprehensive error handling

## Available Features

### UI Frameworks
- **React** - Industry standard with rich ecosystem
- **Vue** - Progressive framework with excellent DX
- **SolidJS** - Performance-focused reactive framework

### Server Frameworks  
- **Express** - Traditional Node.js framework
- **Fastify** - High-performance alternative
- **Hono** - Modern edge-compatible framework
- **H3** - Universal server framework

### Databases & ORMs
- **Drizzle** - Type-safe SQL toolkit
- **Prisma** - Next-generation ORM
- **SQLite** - Embedded database
- **D1** - Cloudflare's distributed SQL

### Authentication
- **Auth0** - Enterprise identity platform
- **AuthJS** - Flexible authentication library

### Deployment Platforms
- **Vercel** - Frontend deployment platform
- **Cloudflare** - Edge computing platform  
- **AWS** - Cloud infrastructure

### Styling & UI
- **TailwindCSS** - Utility-first CSS framework
- **Mantine** - React components library
- **shadcn/ui** - Beautiful component system

### Development Tools
- **ESLint** - JavaScript/TypeScript linting
- **Biome** - Fast formatter and linter
- **Prettier** - Code formatting
- **TypeScript** - Static type checking

### APIs & Communication
- **tRPC** - End-to-end type safety
- **Telefunc** - Remote function calls
- **ts-rest** - Contract-first API design

### Analytics & Monitoring
- **Google Analytics** - Web analytics
- **Sentry** - Error tracking and performance monitoring

## Build System Architecture

### Compilation Pipeline
1. **TypeScript Compilation**: `$*.ts` files → executable transformers
2. **Dependency Resolution**: Cross-boilerplate imports resolved
3. **File Operations**: Static copies and dynamic transformations
4. **Priority Sorting**: Ensures correct override behavior
5. **AST Processing**: Code modifications via Magicast
6. **Output Generation**: Final project structure assembled

### Turbo Configuration
```json
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["files/**", "hooks/**"],
      "outputs": ["dist/**"]
    }
  }
}
```

### Custom Build Commands
- `bati-compile-boilerplate` - Compiles TypeScript transformers
- `pnpm run build` - Full monorepo build
- `pnpm run cli` - Test CLI locally

## User Experience

### CLI Interface
```bash
# Interactive mode
bati my-app

# Direct feature selection  
bati my-app --react --drizzle --vercel

# Force overwrite
bati my-app --force

# Skip git initialization
bati my-app --skip-git
```

### Web Interface
- Interactive feature selection at https://batijs.dev
- Real-time compatibility validation
- Visual preview of selected stack
- One-click project generation

### Generated Project Structure
```
my-app/
├── pages/              # Vike pages
├── components/         # Shared components
├── layouts/           # Layout components
├── server/            # Server-side code
├── database/          # Database schema/queries
├── package.json       # Dependencies and scripts
├── vite.config.ts     # Vite configuration
├── tsconfig.json      # TypeScript config
└── README.md          # Setup instructions
```

## Extension & Customization

### Creating New Boilerplates
```bash
pnpm run new-boilerplate my-feature
```

Creates:
- `/boilerplates/my-feature/` directory
- Basic `package.json` with `bati` config
- Empty `files/` directory for templates
- TypeScript configuration

### Adding Features to Existing Boilerplates
1. Update `bati.if` conditions in `package.json`
2. Add template files to `files/` directory  
3. Create `$*.ts` transformers for dynamic content
4. Define feature in `packages/features/src/features.ts`
5. Add rules in `packages/features/src/rules/`

### Rule Definition Example
```typescript
// packages/features/src/rules/rules.ts
export const FEATURE_RULES = {
  "REACT_COMPILED_ONLY": {
    if: (ctx) => ctx.has("compiled") && !ctx.has("react"),
    type: "error",
    message: "Compiled can only be used with React"
  }
};
```

## Testing Strategy

### Test Categories
- **Unit Tests**: Core utilities and transformations
- **Integration Tests**: Feature combinations
- **E2E Tests**: Full project generation and build
- **Type Tests**: TypeScript compatibility

### Test Execution
```bash
pnpm test          # Unit tests
pnpm test:e2e      # End-to-end tests  
pnpm check-types   # TypeScript validation
```

## Development Workflow

### Local Development
```bash
# Setup
pnpm install
pnpm run build

# Test CLI locally
pnpm run cli

# Create new boilerplate
pnpm run new-boilerplate feature-name

# Format code
pnpm run format

# Lint
pnpm run lint
```

### Release Process
```bash
pnpm run release        # Production release
pnpm run release:beta   # Beta release
pnpm run release:local  # Local testing
```

## Key Design Decisions

### Why Vike?
- **Flexibility**: Not opinionated about UI framework
- **Portability**: Deploy anywhere (SSR, SPA, SSG)
- **Performance**: Optimized build system
- **Community**: Active development and support

### Why AST Transformation?
- **Safety**: No regex-based code modification
- **Precision**: Exact code placement and formatting
- **Type Preservation**: Maintains TypeScript definitions
- **Reliability**: Robust against code style variations

### Why Monorepo?
- **Shared Dependencies**: Common utilities across boilerplates
- **Coordinated Releases**: All features updated together
- **Type Safety**: Cross-package imports with full typing
- **Development Efficiency**: Single build pipeline

### Why Feature Flags?
- **Composability**: Mix and match any compatible features
- **Validation**: Prevent incompatible combinations
- **Extensibility**: Easy to add new features
- **User Experience**: Clear feature selection

## Performance Considerations

### Build Optimization
- **Turbo Caching**: Aggressive caching of build artifacts
- **Parallel Processing**: Concurrent boilerplate compilation
- **Incremental Builds**: Only rebuild changed components
- **Tree Shaking**: Remove unused code from final bundle

### Runtime Optimization
- **Lazy Loading**: Dynamic imports where appropriate
- **Code Splitting**: Separate bundles for different features
- **Asset Optimization**: Minification and compression
- **Caching Strategy**: Proper HTTP caching headers

## Security Considerations

### Input Validation
- **CLI Arguments**: Validated before processing
- **File Paths**: Sanitized to prevent directory traversal
- **User Input**: All prompts validated and escaped

### Code Generation
- **AST Safety**: No string interpolation in generated code
- **Dependency Validation**: All packages verified before inclusion
- **File Permissions**: Appropriate permissions on generated files

This architectural overview provides the foundation for understanding, extending, or recreating the Bâti scaffolding system. The modular design, robust transformation pipeline, and comprehensive feature set make it a powerful tool for modern web development project initialization.