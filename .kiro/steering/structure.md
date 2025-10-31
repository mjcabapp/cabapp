# Project Structure

## Repository Organization

The project follows a monorepo structure with separate mobile and web applications:

```
/
├── .kiro/                    # Kiro configuration and specs
│   ├── specs/               # Feature specifications
│   └── steering/            # Project guidance rules
├── icons/                   # App icons and assets
├── mobile/                  # React Native application (to be created)
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── screens/         # Screen components
│   │   ├── services/        # Business logic and API clients
│   │   ├── utils/           # Helper functions and utilities
│   │   └── types/           # TypeScript type definitions
│   ├── android/             # Android-specific files
│   ├── ios/                 # iOS-specific files
│   └── package.json
└── web/                     # Next.js landing page (to be created)
    ├── src/
    │   ├── components/      # React components
    │   ├── pages/           # Next.js pages
    │   └── styles/          # CSS and styling
    └── package.json
```

## Mobile App Structure (React Native)

### Components Organization
- **components/**: Reusable UI components (InputField, PrimaryButton)
- **screens/**: Full-screen components (RegistrationScreen, WelcomeScreen)
- **services/**: API clients and business logic (SupabaseService, ValidationService)
- **utils/**: Helper functions and constants
- **types/**: TypeScript interfaces and type definitions

### Naming Conventions
- **Components**: PascalCase (e.g., `InputField.tsx`, `PrimaryButton.tsx`)
- **Screens**: PascalCase with "Screen" suffix (e.g., `RegistrationScreen.tsx`)
- **Services**: PascalCase with "Service" suffix (e.g., `SupabaseService.ts`)
- **Utils**: camelCase (e.g., `validation.ts`, `constants.ts`)
- **Types**: camelCase with descriptive names (e.g., `user.types.ts`)

## Web App Structure (Next.js)

### Pages Organization
- **pages/**: Next.js file-based routing
- **components/**: Reusable React components
- **styles/**: Global styles and Tailwind configuration
- **public/**: Static assets (images, icons, favicon)

## Asset Management

### Icons and Images
- Store app icons in `/icons/` directory at repository root
- Use platform-specific icon sizes for mobile app
- Optimize images for web performance
- Follow naming convention: `icon-[size]-[platform].png`

## Configuration Files

### Environment Configuration
- `.env.local`: Local development environment variables
- `.env.production`: Production environment variables
- Keep sensitive keys in environment variables, never commit to repository

### Platform-Specific Configuration
- **React Native**: `react-native.config.js` for native dependencies
- **Next.js**: `next.config.js` for build and deployment settings
- **Supabase**: `supabase/config.toml` for local development

## Code Organization Principles

1. **Separation of Concerns**: Keep UI, business logic, and data access separate
2. **Component Reusability**: Create small, focused, reusable components
3. **Service Layer**: Centralize API calls and business logic in services
4. **Type Safety**: Use TypeScript interfaces for all data structures
5. **Platform Consistency**: Share validation logic between mobile and web when possible