# 🎯 W_IELTS Frontend - Smart IELTS Practice Platform

<div align="center">

![W_IELTS Frontend Logo](https://img.shields.io/badge/W_IELTS-Frontend%20Web%20App-green?style=for-the-badge&logo=next.js)

**Modern Next.js Frontend for IELTS Practice Platform**

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=flat&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)](https://redis.io/)

</div>

---

## 📋 Project Overview

**W_IELTS Frontend** is a modern, responsive web application built with Next.js and TypeScript, designed to provide an intuitive and engaging user experience for IELTS practice tests. The frontend seamlessly integrates with the W_IELTS backend API to deliver a comprehensive learning platform.

### 🎯 Main Objectives
- **Intuitive User Interface** for seamless test-taking experience
- **Responsive Design** optimized for desktop, tablet, and mobile
- **Real-time Features** including timers, auto-save, and live updates
- **Accessibility** following WCAG guidelines
- **Performance** with fast loading and smooth interactions

---

## 🏗️ Frontend Architecture

### Next.js Application Structure
```
frontend/
├── src/
│   ├── app/               # Next.js App Router
│   │   ├── (auth)/        # Auth route group
│   │   ├── (dashboard)/   # Dashboard route group
│   │   ├── test/          # Test pages
│   │   ├── admin/         # Admin pages
│   │   ├── api/           # API Routes (if needed)
│   │   ├── globals.css    # Global styles
│   │   └── layout.tsx     # Root layout
│   ├── components/        # Reusable UI Components
│   │   ├── ui/            # Basic UI components (Button, Input, etc.)
│   │   ├── layout/        # Layout components (Header, Footer, Sidebar)
│   │   ├── test/          # Test-specific components
│   │   │   ├── reading/   # Reading test components
│   │   │   ├── listening/ # Listening test components
│   │   │   └── writing/   # Writing test components
│   │   └── admin/         # Admin dashboard components
│   ├── hooks/             # Custom React Hooks
│   ├── lib/               # Utilities & Config
│   │   ├── api.ts         # API client
│   │   ├── auth.ts        # Authentication
│   │   └── utils.ts       # Utility functions
│   ├── store/             # State Management (Zustand)
│   ├── types/             # TypeScript Type Definitions
│   └── constants/         # Application Constants
├── public/                # Public Assets
├── tests/                 # Test Files
└── docs/                  # Documentation
```

### Component Architecture
- **Next.js App Router**: File-based routing with layouts and route groups
- **Atomic Design Pattern**: Atoms → Molecules → Organisms → Templates → Pages
- **Custom Hooks**: Reusable logic for API calls, state management, and side effects
- **Server Components**: Optimized server-side rendering for better performance
- **Client Components**: Interactive components with "use client" directive
- **Error Boundaries**: Graceful error handling and recovery

---

## 🚀 Key Features

### 🔐 Authentication & User Management
- [x] Login/Register forms with validation
- [x] Protected routes and role-based access
- [x] User profile management
- [x] Password reset functionality
- [x] Session management with auto-refresh

### 📖 Reading Test Interface (60 minutes)
- [x] Split-screen layout (Passage + Questions)
- [x] Interactive question navigation palette
- [x] Support for multiple question types:
  - Multiple Choice (radio buttons)
  - True/False/Not Given
  - Fill in the blanks
  - Matching headings (drag & drop)
- [x] Real-time countdown timer
- [x] Auto-save progress
- [x] Auto-submit on time expiry

### 🎧 Listening Test Interface (~40 minutes)
- [x] Custom audio player with single playback
- [x] All questions displayed on scrollable page
- [x] Automatic transition to review phase (10 minutes)
- [x] Audio controls (play, pause, volume)
- [x] Progress indicator
- [x] Auto-submit functionality

### ✍️ Writing Test Interface (60 minutes)
- [x] Dual-panel layout for Task 1 and Task 2
- [x] Real-time word counter
- [x] Auto-save functionality
- [x] Rich text editor with formatting
- [x] Character and word limits display
- [x] Shared countdown timer

### 👨‍💼 Admin Dashboard
- [x] Secure admin authentication
- [x] Test management interface
- [x] Import new tests with rich forms
- [x] User management
- [x] Statistics and analytics dashboard
- [x] File upload for audio and images

### 📊 Results & Analytics
- [x] Detailed results display
- [x] Score breakdown by section
- [x] Historical performance charts
- [x] Progress tracking
- [x] Export results functionality

### 🎨 UI/UX Features
- [x] Dark/Light theme toggle
- [x] Responsive design for all devices
- [x] Accessibility features (ARIA labels, keyboard navigation)
- [x] Loading states and error handling
- [x] Toast notifications
- [x] Confirmation dialogs

---

## 🛠️ Tech Stack

### Core Technologies
- **Framework**: Next.js 14+ with TypeScript
- **Styling**: Tailwind CSS with custom design system
- **Routing**: Next.js App Router (file-based routing)
- **State Management**: Zustand (lightweight alternative to Redux)
- **HTTP Client**: Built-in fetch with custom API client
- **Form Handling**: React Hook Form with Zod validation
- **Database**: Prisma ORM with PostgreSQL
- **Cache & Queue**: Redis for caching and background jobs

### UI Libraries & Components
- **Component Library**: Radix UI (headless components)
- **Icons**: Lucide React
- **Animations**: Framer Motion
- **Charts**: Recharts
- **Date/Time**: date-fns
- **Audio**: Web Audio API with custom player

### Development Tools
- **Code Quality**: ESLint + Prettier
- **Type Checking**: TypeScript strict mode
- **Testing**: Jest + React Testing Library
- **E2E Testing**: Playwright
- **Bundle Analysis**: Next.js Bundle Analyzer
- **Git Hooks**: Husky + lint-staged
- **Database GUI**: Prisma Studio

### External Services
- **Authentication**: NextAuth.js with JWT tokens
- **File Upload**: Next.js API routes with progress tracking
- **Real-time**: WebSocket for live updates
- **Analytics**: Google Analytics (optional)
- **Audio Storage**: AWS S3 / Cloudinary
- **Queue Processing**: Bull (Redis-based)

---

## 📦 Installation and Setup

### System Requirements
- Node.js 18+
- npm or yarn
- Git

### 1. Clone repository
```bash
git clone https://github.com/your-org/w-ielts-frontend.git
cd w-ielts-frontend
```

### 2. Install dependencies
```bash
npm install
# or
yarn install
```

### 3. Environment configuration
```bash
cp .env.example .env.local
```

Edit the `.env.local` file:
```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/w_ielts_db"

# Redis
REDIS_URL="redis://localhost:6379"

# NextAuth
NEXTAUTH_SECRET="your-nextauth-secret"
NEXTAUTH_URL="http://localhost:3000"

# API Configuration
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000/api
NEXT_PUBLIC_WS_URL=ws://localhost:3000

# External Services
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=your-ga-id

# File Upload
UPLOAD_MAX_SIZE="10485760" # 10MB
ALLOWED_AUDIO_TYPES="audio/mpeg,audio/wav"

# App Configuration
NEXT_PUBLIC_APP_NAME=W_IELTS
NEXT_PUBLIC_APP_VERSION=1.0.0
NODE_ENV=development
```

### 4. Setup database
```bash
# Generate Prisma client
npx prisma generate

# Run database migrations
npx prisma migrate dev

# Seed initial data
npx prisma db seed
```

### 5. Run the development server
```bash
# Development mode
npm run dev
# or
yarn dev

# Build for production
npm run build
# or
yarn build

# Start production server
npm start
# or
yarn start
```

### 6. Test the application
- **Development Server**: http://localhost:3000
- **Production Server**: http://localhost:3000
- **Database GUI**: `npx prisma studio`
- **Storybook**: `npm run storybook` (if configured)

---

## 🧪 Testing

### Run tests
```bash
# Run all tests
npm test
# or
yarn test

# Run tests with watch mode
npm run test:watch
# or
yarn test:watch

# Run tests with coverage
npm run test:coverage
# or
yarn test:coverage

# Run E2E tests
npm run test:e2e
# or
yarn test:e2e

# Run database tests
npm run test:db
# or
yarn test:db
```

### Test structure
```
tests/
├── __mocks__/           # Mock files
├── components/          # Component tests
├── pages/              # Page tests
├── hooks/              # Custom hook tests
├── services/           # API service tests
├── utils/              # Utility function tests
├── e2e/                # End-to-end tests
└── setup.ts            # Test setup
```

---

## 📈 Performance & Optimization

### Performance Metrics
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1
- **First Input Delay**: < 100ms
- **Bundle Size**: < 500KB (gzipped)

### Optimization Strategies
- **Code Splitting**: Route-based and component-based splitting
- **Lazy Loading**: Dynamic imports for heavy components
- **Image Optimization**: WebP format with fallbacks
- **Caching**: Service worker for offline functionality
- **Tree Shaking**: Remove unused code
- **Bundle Analysis**: Regular bundle size monitoring

### Monitoring
- **Performance**: Web Vitals monitoring
- **Error Tracking**: Error boundaries with logging
- **Analytics**: User interaction tracking
- **Bundle Analysis**: Regular size monitoring

---

## 🔒 Security

### Frontend Security
- **Input Validation**: Client-side validation with Zod
- **XSS Protection**: Sanitized user inputs
- **CSRF Protection**: Token-based protection
- **Secure Headers**: Content Security Policy
- **Environment Variables**: Secure handling of sensitive data

### Authentication Security
- **JWT Handling**: Secure token storage and refresh
- **Route Protection**: Private route guards
- **Session Management**: Automatic logout on expiry
- **Role-based Access**: Component-level access control

---

## 🚀 Deployment

### Production Environment
- **Platform**: Vercel / Netlify / AWS S3 + CloudFront
- **CDN**: Global content delivery
- **Domain**: Custom domain with SSL
- **Monitoring**: Error tracking and analytics

### Environment Variables
```env
NODE_ENV=production
DATABASE_URL=postgresql://...
REDIS_URL=redis://...
NEXTAUTH_SECRET=...
NEXTAUTH_URL=https://...
NEXT_PUBLIC_API_BASE_URL=https://api.w-ielts.com
NEXT_PUBLIC_WS_URL=wss://api.w-ielts.com
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=GA_MEASUREMENT_ID
```

### Build & Deploy
```bash
# Build for production
npm run build

# Deploy to Vercel
vercel --prod

# Deploy to Railway
railway deploy

# Deploy to DigitalOcean
npm run deploy:do
```

---

## 🤝 Contributing

### Development Workflow
1. Fork repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Create Pull Request

### Code Standards
- **TypeScript**: Strict mode enabled
- **ESLint**: React + TypeScript configuration
- **Prettier**: Code formatting
- **Conventional Commits**: Commit message format
- **Test Coverage**: Minimum 80%

### Component Guidelines
- **Atomic Design**: Follow atomic design principles
- **Props Interface**: Define clear TypeScript interfaces
- **Documentation**: JSDoc comments for complex components
- **Accessibility**: ARIA labels and keyboard navigation
- **Responsive**: Mobile-first design approach

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 👥 Team

- **Frontend Developer**: [Your Name]
- **UI/UX Designer**: [Designer Name]
- **QA Engineer**: [QA Name]
- **DevOps**: [DevOps Name]

---

## 📞 Support & Contact

- **Email**: frontend@w-ielts.com
- **Documentation**: [Component Storybook](http://localhost:6006)
- **Issues**: [GitHub Issues](https://github.com/your-org/w-ielts-frontend/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-org/w-ielts-frontend/discussions)

---

## 🎯 Roadmap

### Phase 1 (Current - Week 1)
- [x] Project setup and basic structure
- [x] Authentication components
- [x] Basic routing and navigation
- [x] Design system foundation

### Phase 2 (Week 2)
- [ ] Reading test interface
- [ ] Question navigation system
- [ ] Timer and auto-save functionality
- [ ] Mobile responsive design

### Phase 3 (Week 3)
- [ ] Listening test with audio player
- [ ] Writing test interface
- [ ] Admin dashboard
- [ ] Results and analytics

### Phase 4 (Week 4)
- [ ] Performance optimization
- [ ] Testing and bug fixes
- [ ] Accessibility improvements
- [ ] Production deployment

### Future Enhancements
- [ ] Progressive Web App (PWA)
- [ ] Offline functionality
- [ ] Advanced analytics dashboard
- [ ] Multi-language support
- [ ] Voice recognition for speaking tests

---

## 📊 Component Library

### UI Components
```typescript
// Basic Components
Button, Input, Select, Checkbox, Radio, Switch
Modal, Dialog, Toast, Tooltip, Popover
Card, Badge, Avatar, Progress, Spinner

// Layout Components
Container, Grid, Flex, Stack, Divider
Header, Footer, Sidebar, Navigation

// Form Components
Form, Field, Validation, ErrorMessage
FileUpload, DatePicker, TimePicker

// Test Components
QuestionPalette, Timer, AudioPlayer
TextEditor, WordCounter, ProgressBar
```

### Custom Hooks
```typescript
// API Hooks
useApi, useAuth, useTests, useSubmissions

// UI Hooks
useTheme, useLocalStorage, useDebounce
useTimer, useAudio, useAutoSave

// Utility Hooks
useForm, useValidation, usePagination
```

---

<div align="center">

**🎯 W_IELTS Frontend - Smart IELTS Practice Platform**

*Building the future of IELTS preparation with modern web technologies*

[![Made with ❤️](https://img.shields.io/badge/Made%20with-❤️-red?style=flat)](https://github.com/your-org/w-ielts-frontend)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

</div>
