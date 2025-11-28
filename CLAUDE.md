# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

- `npm run dev` - Start development server at http://localhost:5173/
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally

## Architecture Overview

This is a Vue 3 + Vite application with the following key architectural decisions:

### Tech Stack
- **Vue 3** with Composition API and Options API mixed usage
- **Vue Router 4** for client-side routing
- **Vite** as build tool and dev server
- **Sass/SCSS** for styling with scoped styles

### Project Structure
```
src/
├── components/           # Reusable Vue components
│   ├── HeaderComponent.vue    # Site header with navigation
│   └── FooterComponent.vue    # Site footer
├── views/               # Page-level Vue components
│   ├── HomeView.vue          # Homepage route component
│   └── AboutView.vue         # About page route component
├── router/              # Vue Router configuration
│   └── index.js             # Route definitions
└── styles/              # Global SCSS files
    ├── variables.scss       # SCSS variables (colors, spacing, breakpoints)
    └── main.scss           # Global styles and utilities
```

### Styling System
- **SCSS Variables**: All colors, spacing, and breakpoints are centralized in `src/styles/variables.scss`
- **Scoped Styles**: Each Vue component uses `<style lang="scss" scoped>`
- **Import Pattern**: Components import variables with `@import '../styles/variables.scss'`
- **Responsive Design**: Mobile-first approach with breakpoint variables ($mobile: 768px, $tablet: 1024px)

### Component Architecture
- **App.vue**: Root component that contains HeaderComponent, router-view, and FooterComponent in a flex layout
- **Header/Footer**: Shared across all pages, header has responsive mobile menu functionality
- **Views**: Page-level components that represent routes, contain the main content for each page

### Routing
- Uses Vue Router's `createWebHistory()` for clean URLs
- Routes defined in `src/router/index.js`
- Navigation uses `<router-link>` components with automatic active state styling

### Key Implementation Details
- Fixed header with `position: fixed` requires `padding-top: 70px` on main content
- Mobile navigation uses hamburger menu with CSS transforms for animation
- Color theme is dark-based with blue primary colors (#646cff, #535bf2)
- All Chinese language content (Traditional Chinese, zh-TW)