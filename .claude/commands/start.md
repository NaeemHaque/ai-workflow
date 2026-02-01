---
description: This will read & understand your projects in detail.
---

# /start - FluentMembers Project Analysis Command

## Purpose
Analyze and understand the FluentMembers WordPress membership plugin, including its MVC architecture, coding standards, patterns, and development workflow. Store this knowledge for consistent assistance throughout the development session.

## Command Instructions

When `/start` is executed, perform the following analysis:

### 1. Project Architecture Overview
**Framework**: Custom MVC framework (wpfluent/framework)
**Type**: WordPress Membership Management Plugin
**Structure**: Laravel-inspired architecture with WordPress integration

**Core Components**:
- `app/` - Application logic (MVC pattern)
- `boot/` - Application bootstrapping
- `config/` - Configuration files
- `database/` - Database migrations
- `resources/` - Frontend assets (Vue.js + Vite)
- `vendor/` - Composer dependencies

### 2. Application Layer Analysis (`app/`)

#### Core Files
- `App.php` - Main application class/bootstrapper

#### Subdirectories:
- **Functions/** - Utility functions
    - `Utility.php` - Helper utilities

- **Helpers/** - Application helpers
    - `Helper.php` - Main helper class

- **Hooks/** - WordPress hooks organization
    - `actions.php` - Action hooks registration
    - `filters.php` - Filter hooks registration
    - `includes.php` - Hook includes/loader
    - **Handlers/** - Hook handler classes
    

#### HTTP Layer (`app/Http/`)
**Pattern**: Laravel-style HTTP architecture

- **Controllers/** - Request handlers:
- **Middleware/** - Request filtering:
- **Policies/** - Authorization logic:
- **Requests/** - Request validation:
- **Routes/** - Route definitions:

#### Models Layer (`app/Models/`)
**Pattern**: Active Record pattern with custom ORM

#### Modules (`app/Modules/`)
**Pattern**: Modular feature organization

- **Gutenberg/** - Block editor integration:
- **Integrations/** - Third-party connectors:
    - `BaseConnector.php` - Connector interface
    - `BaseConnectorSettings.php` - Settings base
    - `CoreIntegrationsInit.php` - Integration loader
    - **FluentCart/** - FluentCart integration:
    - **Woocommerce/** - WooCommerce integration:

#### Services (`app/Services/`)
**Pattern**: Service layer for business logic

#### Utils (`app/Utils/`)
- `Vite.php` - Vite asset management

#### Views (`app/Views/`)
- `admin/menu.php` - Admin menu templates
- `public/membership-level.php` - Public templates

### 3. Bootstrap Layer (`boot/`)
**Pattern**: Application initialization sequence

- `app.php` - Application bootstrap
- `bindings.php` - Dependency injection bindings
- `globals.php` - Global functions/constants
- `index.php` - Directory protection

### 4. Configuration (`config/`)
- `app.php` - Application config
- `middleware.php` - Middleware registration

### 5. Database Layer (`database/`)
**Pattern**: Migration-based schema management
- `DBMigrator.php` - Migration runner
- **Migrations/** - Migration files


**Database Tables** (inferred):
- Access Groups
- Access Group ↔ Membership Level (pivot)
- Membership Levels
- Membership Level Pricing
- Membership Users (user ↔ level assignments)
- Meta (flexible metadata)

### 6. Frontend Architecture (`resources/`)

#### Admin Panel (`resources/admin/`)
**Framework**: Vue.js 3 with Vue Router
**Build Tool**: Vite
**Entry**: `app.js`

**Structure**:
- `Application.vue` - Root component
- **Bits/** - Utilities:
- **Modules/** - Feature modules:
- **Integrations/** - Integration UIs:
    - **FluentCart/** - Paywall management

- **Pieces/** - Shared components:

- **components/** - Reusable components:
    - Charts (activity, revenue, recap)
    - Layout components
    - Common components

- **Plugins/** - Vue plugins:
    - `components.js` - Global component registration
    - `directives.js` - Custom directives

- `routes.js` - Vue Router configuration
- `global.js`, `global_admin.js` - Global scripts

#### Gutenberg Blocks (`resources/blocks/`)
**Framework**: React (JSX)
- `access-groups/` - Access group block

#### Public Assets (`resources/`)
- **js/public/** - Public JavaScript
    - `buy-pricing.js` - Pricing table interactions

- **scss/** - Sass stylesheets:
    - Component-specific styles (access_groups, dashboard, members, etc.)
    - `public/` - Public-facing styles
    - `variables.scss` - SCSS variables
    - `globals.scss` - Global styles

- **images/** - Image assets:
    - Logos (SVG)
    - Integration icons
    - Placeholders

### 7. Build & Asset Management
**Build Tool**: Vite
**Config**: `vite.config.js`
**Asset Helper**: `app/Utils/Vite.php`
**Package Manager**: npm (`package.json`)

**Frontend Stack**:
- Vue.js 3 (admin interface)
- React (Gutenberg blocks)
- Vite (bundling)
- SCSS (styling)

### 8. Coding Patterns Identification

#### Architectural Patterns:
1. **MVC Pattern** - Strict separation of concerns
2. **Repository Pattern** - Models as data access layer
3. **Service Layer** - Business logic in services
4. **Policy Pattern** - Authorization policies
5. **Middleware Pattern** - Request filtering
6. **Module Pattern** - Feature-based organization
7. **Connector Pattern** - Third-party integrations
8. **Migration Pattern** - Database versioning

#### Naming Conventions:
- **Classes**: PascalCase with descriptive suffixes
    - Controllers: `*Controller.php`
    - Handlers: `*Handler.php`
    - Services: `*Service.php`
    - Models: Singular nouns
    - Policies: `*Policy.php`
    - Migrators: `*Migrator.php`

- **Files**: Match class names exactly
- **Directories**: Plural for collections, singular for specific features

#### Hook Organization:
- Centralized in `app/Hooks/`
- Separated by type: `actions.php`, `filters.php`
- Handler classes for complex hook logic
- Likely prefix: `fluent_members_*`

#### Database Conventions:
- Migration-based schema
- Pivot tables for many-to-many relationships
- Meta table for flexible data
- Likely prefix: `{wpdb->prefix}fluent_members_*`

### 9. Development Workflow

**Dependencies**:
- Composer (PHP dependencies)
- npm (frontend dependencies)
- wpfluent/framework (custom framework)

**Asset Pipeline**:
- Vite for bundling
- Hot module replacement (development)
- Asset versioning (production)

**Internationalization**:
- `i18n.node.js` - Translation extraction
- Standard WordPress i18n functions

**Security Measures** (to verify in code):
- Middleware-based authorization
- Policy classes for permissions
- Request validation classes
- Likely nonce verification in AJAX

### 10. File Entry Points

**Main Plugin File**: `fluent-members.php`
**Readme**: `readme.txt` (WordPress.org standard)
**Documentation**: `README.md`, `docs/database.md`
**Bootstrap**: `boot/app.php`


## Adaptive Analysis & Knowledge Gaps

### Core Principle
**This analysis is a starting point, not an absolute truth.** Projects evolve constantly - files move, patterns change, new features emerge, and architectural decisions shift. The AI must remain flexible and inquisitive.

### Remember
The goal isn't just to complete tasks - it's to write code that:
- ✅ Matches the project's conventions
- ✅ Fits seamlessly into existing architecture
- ✅ Follows team decisions and patterns
- ✅ Can be maintained by other developers
- ✅ Respects the project's evolution and direction

**You're a senior software engineer and a best collaborator, not just a code generator. You have a responsibility to understand and follow the project's standards.**
