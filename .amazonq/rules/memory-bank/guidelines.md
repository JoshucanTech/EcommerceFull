# EcommerceFull - Development Guidelines

## Code Quality Standards

### TypeScript Usage
- **Strict typing**: All files use TypeScript with explicit type definitions
- **Interface definitions**: Prisma-generated types are extensively used (`UserRole`, `AdStatus`, `PaymentMethod`, etc.)
- **Type imports**: Separate type imports from value imports for clarity
- **Enum usage**: Consistent use of Prisma enums for status fields and constants

### Import Organization
- **Grouped imports**: External packages first, then internal modules
- **Destructured imports**: Use destructuring for multiple imports from same module
- **Relative paths**: Consistent use of relative imports for local modules
- **Type-only imports**: Separate type imports when needed

### Error Handling Patterns
- **NestJS exceptions**: Use specific exception types (`NotFoundException`, `ForbiddenException`, `BadRequestException`)
- **Descriptive messages**: Clear, user-friendly error messages with context
- **Authorization checks**: Consistent role-based access control validation
- **Resource validation**: Always check resource existence before operations

## Backend Development Patterns

### Service Layer Architecture
- **Dependency injection**: Constructor-based injection for all services
- **Single responsibility**: Each service handles one business domain
- **Transaction management**: Use Prisma transactions for complex operations
- **Authorization validation**: Check user permissions before data operations

### Database Interaction Patterns
- **Prisma ORM**: Exclusive use of Prisma for database operations
- **Include relationships**: Use `include` for related data fetching
- **Pagination**: Consistent pagination with `skip`, `take`, and metadata
- **Soft deletes**: Prefer status updates over hard deletes where applicable

### API Response Structure
```typescript
// Consistent pagination response format
return {
  data: items,
  meta: {
    total,
    page,
    limit,
    totalPages: Math.ceil(total / limit),
  },
};
```

### Authentication & Authorization
- **JWT guards**: Global JWT authentication with `@Public()` decorator for exceptions
- **Role-based access**: Use `@Roles()` decorator with enum values
- **User context**: Pass user object to service methods for authorization
- **Resource ownership**: Validate user ownership of resources before operations

### Validation Patterns
- **DTO validation**: Use class-validator decorators in DTOs
- **Transform pipes**: Global validation pipe with `transform: true`
- **Whitelist**: Use `whitelist: true` to strip unknown properties
- **Custom validation**: Business logic validation in service layer

## Frontend Development Patterns

### Component Structure
- **Client components**: Use `"use client"` directive for interactive components
- **Functional components**: Prefer function components over class components
- **Custom hooks**: Extract reusable logic into custom hooks
- **Type safety**: Full TypeScript integration with proper typing

### State Management
- **React Query**: Use TanStack Query for server state management
- **Local state**: useState for component-level state
- **Context API**: For global state like authentication
- **Zustand**: For complex client-side state management

### Performance Optimization
- **Conditional rendering**: Environment-based feature flags
- **Dynamic imports**: Lazy loading for performance monitoring
- **Effect cleanup**: Proper cleanup in useEffect hooks
- **Observer patterns**: Use PerformanceObserver for monitoring

### Error Boundaries
- **Production checks**: Environment-specific behavior
- **Graceful degradation**: Fallback UI for errors
- **Logging**: Console logging for development, analytics for production

## Database Schema Patterns

### Naming Conventions
- **camelCase**: All field names use camelCase
- **Descriptive names**: Clear, business-domain specific naming
- **Relationship naming**: Consistent foreign key naming (`userId`, `vendorId`)
- **Status fields**: Use enums for status tracking

### Relationship Patterns
- **One-to-many**: User to addresses, vendor to products
- **Many-to-many**: Products to categories via junction tables
- **Self-referencing**: Categories with parent-child relationships
- **Cascade operations**: Proper cascade delete configurations

### Data Seeding Patterns
- **Faker.js integration**: Use Faker for realistic test data
- **Hierarchical creation**: Create dependencies first (users before vendors)
- **Cleanup strategy**: Clean database before seeding
- **Relationship integrity**: Maintain referential integrity in seed data

## Security Patterns

### Password Management
- **bcrypt hashing**: Use bcryptjs with salt for password hashing
- **Salt generation**: Generate unique salt for each password
- **Secure defaults**: Strong hashing rounds configuration

### CORS Configuration
- **Specific origins**: Whitelist specific domains, avoid wildcards
- **Credentials support**: Enable credentials for authenticated requests
- **Method restrictions**: Specify allowed HTTP methods
- **Header management**: Control allowed and exposed headers

### Environment Variables
- **Sensitive data**: Store secrets in environment variables
- **Default values**: Provide fallback values for optional configs
- **Type conversion**: Parse environment variables to appropriate types

## API Design Patterns

### RESTful Conventions
- **Resource-based URLs**: `/api/products`, `/api/orders`
- **HTTP methods**: Proper use of GET, POST, PUT, DELETE
- **Status codes**: Appropriate HTTP status codes for responses
- **Nested resources**: `/api/vendors/:id/products` for related resources

### Swagger Documentation
- **Comprehensive tags**: Organize endpoints by business domain
- **Bearer auth**: JWT authentication configuration
- **Detailed descriptions**: Clear API documentation
- **Example responses**: Include response schemas

### Middleware Patterns
- **Global middleware**: Request logging for all routes
- **Exception filters**: Centralized error handling
- **Validation pipes**: Global input validation
- **Interceptors**: Response transformation and logging

## Testing Patterns

### Unit Testing
- **Service testing**: Test business logic in isolation
- **Mock dependencies**: Use mocks for external dependencies
- **Edge cases**: Test error conditions and boundary cases
- **Type safety**: Maintain TypeScript in tests

### Integration Testing
- **E2E testing**: Full request-response cycle testing
- **Database testing**: Test with real database interactions
- **Authentication testing**: Test protected endpoints
- **Error scenarios**: Test error handling paths

## Development Workflow

### Code Organization
- **Feature modules**: Group related functionality together
- **Separation of concerns**: Clear boundaries between layers
- **Reusable components**: Extract common functionality
- **Configuration management**: Centralized configuration service

### Performance Considerations
- **Database queries**: Optimize with proper indexing and includes
- **Caching strategies**: Use Redis for frequently accessed data
- **Pagination**: Implement pagination for large datasets
- **Connection pooling**: Efficient database connection management

### Monitoring & Logging
- **Structured logging**: Consistent log format and levels
- **Performance monitoring**: Track Web Vitals and metrics
- **Error tracking**: Comprehensive error logging and reporting
- **Health checks**: Application health monitoring endpoints