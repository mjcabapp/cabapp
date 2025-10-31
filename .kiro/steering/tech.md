# Technology Stack

## Mobile Application (React Native)
- **Framework**: React Native 0.74+
- **Navigation**: React Navigation for screen transitions
- **State Management**: React hooks and context API
- **Storage**: AsyncStorage for local data persistence
- **Validation**: Custom validation utilities with real-time feedback

## Web Application (Next.js)
- **Framework**: Next.js with TypeScript
- **Styling**: Tailwind CSS
- **Hosting**: Vercel deployment
- **SEO**: Meta tags and structured data optimization

## Backend Services
- **Authentication**: Supabase Auth with email/password
- **Database**: Supabase PostgreSQL with Row Level Security (RLS)
- **API**: Supabase client SDK for React Native and Next.js

## Development Tools
- **Package Manager**: npm or yarn
- **Environment**: Development and production environment separation
- **Code Quality**: ESLint and Prettier for consistent formatting

## Common Commands

### React Native Development
```bash
# Install dependencies
npm install

# Start Metro bundler
npx react-native start

# Run on iOS simulator
npx react-native run-ios

# Run on Android emulator
npx react-native run-android

# Clean build cache
npx react-native clean
```

### Next.js Development
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Deploy to Vercel
vercel --prod
```

### Supabase Setup
```bash
# Install Supabase CLI
npm install -g @supabase/cli

# Initialize Supabase project
supabase init

# Start local development
supabase start

# Generate TypeScript types
supabase gen types typescript
```

## Environment Variables
- `SUPABASE_URL`: Supabase project URL
- `SUPABASE_ANON_KEY`: Supabase anonymous key
- `NODE_ENV`: Environment (development/production)