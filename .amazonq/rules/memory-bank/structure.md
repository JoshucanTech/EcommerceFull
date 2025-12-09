# EcommerceFull - Project Structure

## Root Directory Organization
```
aaa/
├── nest/          # Backend API (NestJS)
├── UI/            # Frontend (Next.js)
├── .yoyo/         # Development snapshots and embeddings
└── docker-compose.yml  # Multi-service orchestration
```

## Backend Architecture (nest/)

### Core Structure
- **src/**: Main application source code
- **prisma/**: Database schema, migrations, and seeding
- **test/**: End-to-end testing suite
- **supabase/**: Database configuration and management

### Feature Modules
Each business domain is organized as a self-contained module:

#### Authentication & Authorization
- `auth/`: JWT authentication, Google OAuth, guards, strategies
- `users/`: User management, profiles, addresses, settings

#### E-commerce Core
- `products/`: Product management, variants, recommendations, cleanup
- `categories/`: Product categorization and hierarchy
- `cart/`: Shopping cart operations and calculations
- `orders/`: Order processing, status management, payment tracking
- `payments/`: Payment processing with Flutterwave integration

#### Vendor & Marketplace
- `vendors/`: Vendor registration, applications, management
- `advertisements/`: Multi-platform ad management and analytics
- `shipping/`: Shipping zones, methods, cost calculations
- `deliveries/`: Delivery assignment and tracking

#### Customer Engagement
- `reviews/`: Product reviews and ratings
- `wishlist/`: Customer wishlist management
- `notifications/`: Real-time notifications via WebSocket
- `comments/`: Product and vendor comments

#### Operations & Analytics
- `riders/`: Delivery rider management and tracking
- `flash-sales/`: Time-limited promotional sales
- `promotions/`: Coupon and discount management
- `real-time/`: WebSocket gateway for live updates

### Infrastructure Components
- `prisma/`: Database service and connection management
- `config/`: Application configuration management
- `redis/`: Caching and session management
- `health/`: Application health monitoring
- `exceptions/`: Custom error handling and filters

## Frontend Architecture (UI/)

### Application Structure
- **app/**: Next.js 13+ App Router with nested layouts
- **components/**: Reusable UI components and business logic
- **hooks/**: Custom React hooks for state and API management
- **services/**: API communication layer
- **types/**: TypeScript type definitions

### Route Organization
#### Public Routes (`(public)/`)
- Landing page, product catalog, authentication
- Shopping cart, checkout, vendor profiles
- Categories, search, and product details

#### Protected Dashboards
- `dashboard/`: Multi-role dashboard (buyer, vendor, admin)
- `rider-dashboard/`: Delivery rider interface
- Specialized views for orders, analytics, inventory

### Component Architecture
#### UI Components (`components/ui/`)
- Shadcn/ui based design system
- Reusable form elements, data tables, charts
- Responsive navigation and layout components

#### Business Components
- `dashboard/`: Role-specific dashboard components
- `publicUI/`: Landing page and marketing components
- `gen/`: Generated product page components
- `shipping/`: Shipping calculation and display

### State Management
- **React Query**: Server state and caching
- **Zustand**: Client-side state management
- **Context API**: Authentication and role management

## Database Architecture

### Prisma Schema Organization
Modular schema files in `prisma/models/`:
- `user.prisma`: User accounts and authentication
- `product.prisma`: Product catalog and variants
- `order.prisma`: Order processing and tracking
- `vendor.prisma`: Vendor management and applications
- `shipping.prisma`: Shipping methods and zones
- `advertisement.prisma`: Advertisement campaigns
- `cart.prisma`: Shopping cart persistence
- `payment.prisma`: Payment processing records

### Migration Strategy
- Incremental migrations with descriptive naming
- Seed data for development and testing
- Database relationship integrity enforcement

## Architectural Patterns

### Backend Patterns
- **Modular Architecture**: Domain-driven module organization
- **Dependency Injection**: NestJS IoC container
- **Repository Pattern**: Prisma service abstraction
- **Guard Pattern**: Authentication and authorization
- **Interceptor Pattern**: Logging and response transformation

### Frontend Patterns
- **Component Composition**: Reusable UI building blocks
- **Custom Hooks**: Business logic abstraction
- **Service Layer**: API communication centralization
- **Route Protection**: Role-based access control
- **Responsive Design**: Mobile-first approach

### Integration Patterns
- **RESTful API**: Standard HTTP communication
- **WebSocket**: Real-time bidirectional communication
- **JWT Authentication**: Stateless session management
- **Redis Caching**: Performance optimization
- **Docker Containerization**: Development and deployment consistency