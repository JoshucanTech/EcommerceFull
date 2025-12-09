# EcommerceFull - Technology Stack

## Backend Technology Stack

### Core Framework
- **NestJS 11.0.1**: Progressive Node.js framework with TypeScript
- **Node.js**: JavaScript runtime environment
- **TypeScript 5.8.3**: Static type checking and modern JavaScript features

### Database & ORM
- **Prisma 6.11.1**: Next-generation ORM with type safety
- **PostgreSQL**: Primary database (via Supabase)
- **Redis (ioredis 5.6.1)**: Caching and session management

### Authentication & Security
- **Passport.js**: Authentication middleware
- **JWT (jsonwebtoken)**: Stateless authentication tokens
- **bcryptjs**: Password hashing
- **Google OAuth 2.0**: Social authentication

### Real-time & Communication
- **Socket.IO 4.8.1**: WebSocket implementation for real-time features
- **WebSocket Gateway**: NestJS WebSocket integration

### Payment Integration
- **Flutterwave Node.js SDK**: Payment processing
- **Stripe-compatible APIs**: Payment method management

### Development Tools
- **ESLint 9.18.0**: Code linting with TypeScript support
- **Prettier 3.4.2**: Code formatting
- **Jest 29.7.0**: Testing framework
- **Nodemon 3.1.10**: Development auto-reload
- **SWC**: Fast TypeScript/JavaScript compiler

## Frontend Technology Stack

### Core Framework
- **Next.js 15.1.0**: React framework with App Router
- **React 19**: Latest React with concurrent features
- **TypeScript 5**: Static type checking

### UI & Styling
- **Tailwind CSS 3.4.17**: Utility-first CSS framework
- **Shadcn/ui**: Modern component library built on Radix UI
- **Radix UI**: Unstyled, accessible UI primitives
- **Lucide React**: Modern icon library

### State Management
- **TanStack Query 5.74.4**: Server state management and caching
- **Zustand 5.0.3**: Lightweight client state management
- **React Hook Form**: Form state and validation
- **Zod**: Schema validation

### Development & Build Tools
- **PostCSS**: CSS processing
- **Autoprefixer**: CSS vendor prefixing
- **ESLint**: Code linting
- **TypeScript**: Static type checking

### Additional Libraries
- **Axios 1.8.4**: HTTP client for API requests
- **js-cookie**: Cookie management
- **jwt-decode**: JWT token decoding
- **date-fns**: Date manipulation utilities
- **React Share**: Social sharing components

## Development Environment

### Backend Development Commands
```bash
# Development with hot reload
npm run dev

# Debug mode
npm run debug

# Production build
npm run build
npm run start:prod

# Database operations
npx prisma migrate dev
npx prisma db seed
npx prisma studio

# Testing
npm run test
npm run test:e2e
```

### Frontend Development Commands
```bash
# Development server (port 2000)
npm run dev

# Production build
npm run build
npm run start

# Code quality
npm run lint
```

### Docker Configuration
- **Multi-service setup**: Backend, frontend, database, Redis
- **Development containers**: Hot reload and debugging support
- **Production optimization**: Multi-stage builds and caching

## Database Configuration

### Prisma Setup
- **Schema location**: `prisma/schema.prisma`
- **Model organization**: Modular files in `prisma/models/`
- **Migration strategy**: Incremental with descriptive names
- **Seeding**: Automated test data generation with Faker.js

### Connection Management
- **Connection pooling**: Prisma connection management
- **Environment variables**: Secure credential management
- **Database URL**: Configurable for different environments

## Environment Variables

### Backend (.env)
```
DATABASE_URL=postgresql://...
JWT_SECRET=...
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
FLUTTERWAVE_PUBLIC_KEY=...
FLUTTERWAVE_SECRET_KEY=...
REDIS_URL=...
```

### Frontend (.env)
```
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_FLUTTERWAVE_PUBLIC_KEY=...
```

## Build & Deployment

### Backend Build Process
- TypeScript compilation to JavaScript
- Prisma client generation
- Docker containerization with multi-stage builds
- Environment-specific configuration

### Frontend Build Process
- Next.js static optimization
- Tailwind CSS purging and optimization
- TypeScript type checking
- Asset optimization and bundling

### Development Workflow
1. **Local Development**: Hot reload with nodemon/Next.js dev server
2. **Database Management**: Prisma migrations and seeding
3. **Code Quality**: ESLint, Prettier, TypeScript checking
4. **Testing**: Jest unit tests and e2e testing
5. **Containerization**: Docker Compose for full stack development

## Performance Optimizations

### Backend
- Redis caching for frequently accessed data
- Database query optimization with Prisma
- Connection pooling and query batching
- Efficient WebSocket connection management

### Frontend
- Next.js App Router with streaming and suspense
- TanStack Query for intelligent caching
- Code splitting and lazy loading
- Image optimization with Next.js Image component
- Progressive Web App features