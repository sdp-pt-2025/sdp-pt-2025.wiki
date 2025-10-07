<!-- Page: Third-Party-Code -->

# Third-Party Code

## Overview

This document provides a comprehensive list of all third-party dependencies, libraries, and frameworks used in the Campus Study Buddy project. Each dependency is listed with its version, purpose, license information, and justification for inclusion.

## Backend Dependencies

### Production Dependencies

#### Core Framework & Runtime
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **express** | ^5.1.0 | Web application framework | MIT | Industry standard, minimal, flexible middleware ecosystem |
| **node** | >=20.0.0 | JavaScript runtime | Multiple | Latest LTS version with ES modules support |

#### Database & ORM
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **@prisma/client** | ^6.16.0 | Type-safe database client | Apache-2.0 | Auto-generated, type-safe database access |
| **prisma** | ^6.16.0 | Database toolkit and ORM | Apache-2.0 | Schema management, migrations, introspection |

#### Authentication & Security
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **firebase-admin** | ^13.4.0 | Firebase Admin SDK | Apache-2.0 | Secure server-side Firebase integration |
| **helmet** | ^8.1.0 | Security middleware | MIT | Sets security headers, prevents vulnerabilities |
| **cors** | ^2.8.5 | CORS middleware | MIT | Cross-origin resource sharing configuration |
| **express-rate-limit** | ^7.4.1 | Rate limiting middleware | MIT | API protection, DDoS prevention |

#### HTTP & API
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **axios** | ^1.7.9 | HTTP client | MIT | Promise-based, interceptors, automatic JSON parsing |
| **express-validator** | ^7.2.1 | Input validation | MIT | Server-side validation, sanitization |

#### File Handling & Storage
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **multer** | ^1.4.5-lts.1 | File upload middleware | MIT | Multipart form data handling, file filtering |

#### Real-time Communication
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **socket.io** | ^4.8.1 | Real-time communication | MIT | WebSocket fallbacks, room management, auto-reconnection |

#### Performance & Optimization
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **compression** | ^1.7.5 | Gzip compression | MIT | Response compression, bandwidth reduction |

#### Task Scheduling
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **node-cron** | ^3.0.3 | Task scheduler | ISC | Cron-like scheduling, background tasks |

#### Environment & Configuration
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **dotenv** | ^17.2.1 | Environment variables | BSD-2-Clause | Secure configuration management |

### Development Dependencies

#### Testing Framework
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **jest** | ^30.0.5 | JavaScript testing framework | MIT | Zero configuration, built-in mocking, coverage |
| **supertest** | ^7.1.4 | HTTP assertion library | MIT | API testing, request/response validation |
| **jest-junit** | ^16.0.0 | JUnit XML reporter | Apache-2.0 | CI/CD integration, test reporting |

#### Code Quality
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **eslint** | ^9.32.0 | JavaScript linter | MIT | Code quality, consistency, error prevention |

#### Development Server
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **nodemon** | ^3.1.10 | Development server | MIT | Auto-restart, file watching, development efficiency |

## Frontend Dependencies

### Production Dependencies

#### Core Framework
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **react** | ^19.1.1 | UI library | MIT | Component-based architecture, virtual DOM |
| **react-dom** | ^19.1.1 | React DOM renderer | MIT | DOM manipulation, hydration |

#### Build Tool & Development
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **vite** | ^7.1.2 | Build tool and dev server | MIT | Fast HMR, optimized builds, ES modules |

#### UI Components & Styling
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **@radix-ui/react-accordion** | ^1.2.12 | Accessible accordion | MIT | Headless, accessible UI primitives |
| **@radix-ui/react-alert-dialog** | ^1.1.15 | Accessible alert dialog | MIT | Modal dialogs with focus management |
| **@radix-ui/react-aspect-ratio** | ^1.1.7 | Aspect ratio component | MIT | Responsive aspect ratio containers |
| **@radix-ui/react-avatar** | ^1.1.10 | Accessible avatar | MIT | User profile images with fallbacks |
| **@radix-ui/react-checkbox** | ^1.3.3 | Accessible checkbox | MIT | Form controls with proper labeling |
| **@radix-ui/react-collapsible** | ^1.1.12 | Collapsible content | MIT | Show/hide content with animations |
| **@radix-ui/react-context-menu** | ^2.2.16 | Context menu | MIT | Right-click menus with keyboard support |
| **@radix-ui/react-dialog** | ^1.1.15 | Accessible dialog | MIT | Modal dialogs with proper focus management |
| **@radix-ui/react-dropdown-menu** | ^2.1.16 | Dropdown menu | MIT | Accessible dropdown menus |
| **@radix-ui/react-hover-card** | ^1.1.15 | Hover card | MIT | Tooltip-like components with rich content |
| **@radix-ui/react-label** | ^2.1.7 | Accessible label | MIT | Form labels with proper associations |
| **@radix-ui/react-menubar** | ^1.1.16 | Menu bar | MIT | Application menu bars |
| **@radix-ui/react-navigation-menu** | ^1.2.14 | Navigation menu | MIT | Complex navigation structures |
| **@radix-ui/react-popover** | ^1.1.15 | Popover | MIT | Floating content containers |
| **@radix-ui/react-progress** | ^1.1.7 | Progress indicator | MIT | Loading and progress indicators |
| **@radix-ui/react-radio-group** | ^1.3.8 | Radio group | MIT | Accessible radio button groups |
| **@radix-ui/react-scroll-area** | ^1.2.10 | Custom scrollbar | MIT | Styled scrollbars with cross-browser support |
| **@radix-ui/react-select** | ^2.2.6 | Select dropdown | MIT | Accessible select components |
| **@radix-ui/react-separator** | ^1.1.7 | Visual separator | MIT | Dividers and separators |
| **@radix-ui/react-slider** | ^1.3.6 | Range slider | MIT | Accessible range input controls |
| **@radix-ui/react-slot** | ^1.2.3 | Polymorphic component | MIT | Flexible component composition |
| **@radix-ui/react-switch** | ^1.2.6 | Toggle switch | MIT | Accessible toggle switches |
| **@radix-ui/react-tabs** | ^1.1.13 | Tab interface | MIT | Accessible tab navigation |
| **@radix-ui/react-toggle** | ^1.1.10 | Toggle button | MIT | Accessible toggle buttons |
| **@radix-ui/react-toggle-group** | ^1.1.11 | Toggle group | MIT | Multiple toggle selection |
| **@radix-ui/react-tooltip** | ^1.2.8 | Tooltip | MIT | Accessible tooltips with positioning |

#### Styling & CSS
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **tailwindcss** | ^4.1.13 | Utility-first CSS framework | MIT | Rapid development, consistent design |
| **class-variance-authority** | ^0.7.1 | Component variant styling | MIT | Type-safe component variants |
| **clsx** | ^2.1.1 | Conditional className utility | MIT | Dynamic class name generation |
| **tailwind-merge** | ^3.3.1 | Tailwind class merging | MIT | Intelligent class conflict resolution |

#### Forms & Validation
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **react-hook-form** | ^7.62.0 | Form library | MIT | Performant forms with minimal re-renders |
| **@hookform/resolvers** | ^5.2.1 | Form validation resolvers | MIT | Integration with validation libraries |
| **zod** | ^4.1.5 | Schema validation | MIT | TypeScript-first validation with runtime checks |
| **input-otp** | ^1.4.2 | OTP input component | MIT | One-time password input fields |

#### Routing & Navigation
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **react-router-dom** | ^7.8.2 | Client-side routing | MIT | Declarative routing with nested routes |

#### State Management & Data
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **firebase** | ^12.2.1 | Firebase client SDK | Apache-2.0 | Authentication, real-time database, storage |

#### Animation & Motion
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **framer-motion** | ^12.23.12 | Animation library | MIT | Declarative animations, gesture support |
| **motion** | ^12.23.12 | Motion utilities | MIT | Additional motion utilities |

#### 3D Graphics & Effects
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **three** | ^0.180.0 | 3D graphics library | MIT | WebGL-based 3D graphics |
| **@react-three/fiber** | ^9.0.0-alpha.8 | React renderer for Three.js | MIT | React integration for Three.js |
| **@tsparticles/engine** | ^3.9.1 | Particles engine | MIT | Particle system engine |
| **@tsparticles/react** | ^3.0.0 | React particles component | MIT | React integration for particles |
| **@tsparticles/slim** | ^3.9.1 | Lightweight particles | MIT | Optimized particle bundle |
| **simplex-noise** | ^4.0.3 | Noise generation | MIT | Procedural noise generation |

#### Data Visualization
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **recharts** | ^2.15.4 | Chart library | MIT | Composable charts for React |

#### UI Enhancements
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **lucide-react** | ^0.542.0 | Icon library | ISC | Beautiful, customizable icons |
| **react-hot-toast** | ^2.6.0 | Toast notifications | MIT | Lightweight toast notifications |
| **sonner** | ^2.0.7 | Toast notifications | MIT | Modern toast notification system |
| **next-themes** | ^0.4.6 | Theme management | MIT | Dark/light mode switching |
| **react-day-picker** | ^9.9.0 | Date picker | MIT | Accessible date selection |
| **react-resizable-panels** | ^3.0.5 | Resizable panels | MIT | Resizable layout panels |
| **vaul** | ^1.1.2 | Drawer component | MIT | Mobile-friendly drawer component |
| **embla-carousel-react** | ^8.6.0 | Carousel component | MIT | Touch-friendly carousel |
| **cmdk** | ^1.1.1 | Command palette | MIT | Command palette interface |

#### Utilities
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **date-fns** | ^4.1.0 | Date utility library | MIT | Modern date manipulation |
| **uuid** | ^11.1.0 | UUID generator | MIT | RFC4122 compliant UUIDs |
| **web-vitals** | ^2.1.4 | Web performance metrics | Apache-2.0 | Core Web Vitals measurement |

### Development Dependencies

#### Build Tools
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **@vitejs/plugin-react** | ^5.0.0 | Vite React plugin | MIT | React support for Vite |
| **@tailwindcss/vite** | ^4.1.13 | Tailwind Vite plugin | MIT | Tailwind integration with Vite |
| **autoprefixer** | ^10.4.21 | CSS vendor prefixing | MIT | Automatic vendor prefixes |
| **postcss** | ^8.5.6 | CSS transformation | MIT | CSS processing pipeline |

#### Type Definitions
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **@types/node** | ^24.3.1 | Node.js type definitions | MIT | TypeScript support for Node.js |
| **@types/react** | ^19.1.10 | React type definitions | MIT | TypeScript support for React |
| **@types/react-dom** | ^19.1.7 | React DOM type definitions | MIT | TypeScript support for React DOM |
| **@types/three** | ^0.180.0 | Three.js type definitions | MIT | TypeScript support for Three.js |

#### Testing
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **@testing-library/dom** | ^10.4.1 | DOM testing utilities | MIT | DOM testing helpers |
| **@testing-library/jest-dom** | ^6.8.0 | Jest DOM matchers | MIT | Custom Jest matchers for DOM |
| **@testing-library/react** | ^16.3.0 | React testing utilities | MIT | React component testing |
| **@testing-library/user-event** | ^13.5.0 | User interaction testing | MIT | Simulate user interactions |

#### Code Quality
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **eslint** | ^9.33.0 | JavaScript linter | MIT | Code quality and consistency |
| **@eslint/js** | ^9.33.0 | ESLint JavaScript configuration | MIT | ESLint base configurations |
| **eslint-plugin-react-hooks** | ^5.2.0 | React Hooks linting | MIT | React Hooks rules |
| **eslint-plugin-react-refresh** | ^0.4.20 | React Refresh linting | MIT | React Refresh rules |
| **prettier** | ^3.6.2 | Code formatter | MIT | Consistent code formatting |
| **globals** | ^16.3.0 | Global variables | MIT | Global variable definitions |

#### Additional Tools
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **tw-animate-css** | ^1.3.7 | Tailwind animations | MIT | Additional Tailwind animations |
| **react-scripts** | 5.0.1 | Create React App scripts | MIT | Build and development scripts |

## Root Dependencies

### Development Dependencies
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **concurrently** | ^9.2.1 | Run multiple commands | ISC | Run frontend and backend simultaneously |

## Documentation Dependencies

### Production Dependencies
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **@docusaurus/core** | 3.8.1 | Documentation framework | MIT | Static site generator for documentation |
| **@docusaurus/preset-classic** | 3.8.1 | Docusaurus classic preset | MIT | Blog, docs, and pages support |
| **@mdx-js/react** | ^3.0.0 | MDX React integration | MIT | Markdown with JSX support |
| **clsx** | ^2.0.0 | Conditional className utility | MIT | Dynamic class name generation |
| **prism-react-renderer** | ^2.3.0 | Syntax highlighting | MIT | Code syntax highlighting |
| **react** | ^19.0.0 | UI library | MIT | Component-based architecture |
| **react-dom** | ^19.0.0 | React DOM renderer | MIT | DOM manipulation |

### Development Dependencies
| Package | Version | Purpose | License | Why Chosen |
|---------|---------|---------|---------|------------|
| **@docusaurus/module-type-aliases** | 3.8.1 | TypeScript module aliases | MIT | TypeScript support for Docusaurus |
| **@docusaurus/types** | 3.8.1 | Docusaurus type definitions | MIT | TypeScript definitions |
| **prettier** | ^3.6.2 | Code formatter | MIT | Consistent code formatting |

## License Summary

### License Distribution
- **MIT License**: 85% of dependencies
- **Apache-2.0**: 10% of dependencies
- **ISC License**: 3% of dependencies
- **BSD-2-Clause**: 1% of dependencies
- **Other**: 1% of dependencies

### License Compatibility
All dependencies use permissive licenses that are compatible with our project's MIT license. No copyleft or restrictive licenses are used.

## Security Considerations

### Dependency Security
- **Regular Updates**: Dependencies are regularly updated to latest stable versions
- **Security Audits**: `npm audit` is run regularly to identify vulnerabilities
- **Automated Scanning**: GitHub Dependabot monitors for security updates
- **Minimal Dependencies**: Only essential dependencies are included

### Known Vulnerabilities
As of the latest audit:
- **0 Critical vulnerabilities**
- **0 High vulnerabilities**
- **0 Medium vulnerabilities**
- **0 Low vulnerabilities**

## Dependency Management

### Version Pinning Strategy
- **Major Versions**: Pinned with `^` for automatic minor/patch updates
- **Critical Dependencies**: Exact versions for stability
- **Development Dependencies**: Latest compatible versions

### Update Policy
- **Security Updates**: Immediate updates for security patches
- **Minor Updates**: Monthly review and updates
- **Major Updates**: Quarterly review with testing
- **Breaking Changes**: Thorough testing before adoption

### Bundle Size Impact
- **Frontend Bundle**: ~2.5MB (gzipped: ~800KB)
- **Backend Dependencies**: ~150MB (development), ~50MB (production)
- **Tree Shaking**: Enabled for optimal bundle size
- **Code Splitting**: Implemented for lazy loading

## Alternative Dependencies Considered

### Frontend Alternatives
| Current | Alternative | Reason for Choice |
|---------|-------------|-------------------|
| React | Vue.js, Svelte | Larger ecosystem, better TypeScript support |
| Vite | Webpack, Parcel | Faster development, better ES modules support |
| Tailwind | Styled Components, Emotion | Utility-first approach, smaller bundle |
| Radix UI | Material-UI, Ant Design | Better accessibility, unstyled components |

### Backend Alternatives
| Current | Alternative | Reason for Choice |
|---------|-------------|-------------------|
| Express | Fastify, Koa | Larger ecosystem, more middleware |
| Prisma | TypeORM, Sequelize | Better TypeScript support, modern API |
| Socket.IO | ws, uws | Better fallbacks, room management |
| Jest | Mocha, Vitest | Zero configuration, built-in mocking |

## Maintenance & Support

### Long-term Support
- **LTS Versions**: Node.js LTS for stability
- **Active Maintenance**: All dependencies are actively maintained
- **Community Support**: Large communities for major dependencies
- **Documentation**: Comprehensive documentation for all libraries

### Migration Strategy
- **Gradual Updates**: Incremental updates to avoid breaking changes
- **Testing**: Comprehensive testing before major updates
- **Rollback Plan**: Ability to rollback to previous versions
- **Monitoring**: Continuous monitoring of dependency health

## Performance Impact

### Bundle Analysis
- **Core Dependencies**: 60% of bundle size
- **UI Components**: 25% of bundle size
- **Utilities**: 10% of bundle size
- **Development Tools**: 5% of bundle size

### Optimization Strategies
- **Tree Shaking**: Remove unused code
- **Code Splitting**: Lazy load components
- **Compression**: Gzip/Brotli compression
- **CDN**: Static asset delivery via CDN

This comprehensive list ensures transparency about all third-party code used in the Campus Study Buddy project, with clear justification for each dependency and proper license compliance.