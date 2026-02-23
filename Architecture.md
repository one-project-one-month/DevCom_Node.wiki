# Architecture Overview

This document explains the architecture and design patterns used in the DevCom Social Media API.

## Architecture Pattern

The project follows a **layered architecture** pattern, similar to Spring Boot's layered approach:

```
Controller → Service → Repository → Model
```

### Layer Responsibilities

1. **Controller Layer** (`*.controller.ts`)
   - Handles HTTP requests and responses
   - Validates input using DTOs
   - Calls service layer
   - Returns formatted responses

2. **Service Layer** (`*.service.ts`)
   - Contains business logic
   - Orchestrates multiple repositories
   - Handles transactions
   - Implements business rules

3. **Repository Layer** (`*.repository.ts`)
   - Direct database interactions
   - No business logic
   - CRUD operations
   - Query building

4. **Model Layer** (`*.model.ts`)
   - Mongoose schemas
   - Data validation
   - Database indexes
   - Document structure

## Project Structure

```
src/
├── app.ts                    # Express app setup
├── server.ts                 # Server entry point
│
├── config/                   # Configuration
│   ├── env.ts               # Environment variables
│   ├── database.ts          # MongoDB connection
│   └── logger.ts            # Winston logger
│
├── modules/                  # Feature modules
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── auth.repository.ts
│   │   ├── auth.dto.ts
│   │   └── auth.routes.ts
│   ├── user/
│   ├── post/
│   ├── comment/
│   ├── reaction/
│   ├── feed/
│   └── tag/
│
├── common/                    # Shared utilities
│   ├── middleware/
│   │   ├── auth.middleware.ts
│   │   └── errorHandler.ts
│   ├── utils/
│   │   └── asyncHandler.ts
│   ├── constants/
│   ├── types/
│   └── exceptions/
│
├── routes/                    # Route aggregation
│   └── index.ts
│
└── database/                  # Database layer
    ├── models/
    │   ├── User.model.ts
    │   ├── Post.model.ts
    │   ├── Comment.model.ts
    │   ├── Reaction.model.ts
    │   └── Tag.model.ts
    └── indexes.ts
```

## Module Structure

Each feature module is self-contained:

```
module-name/
├── module-name.controller.ts  # HTTP handlers
├── module-name.service.ts     # Business logic
├── module-name.repository.ts  # Data access
├── module-name.dto.ts         # Data transfer objects
└── module-name.routes.ts      # Route definitions
```

## Data Flow

### Request Flow

```
1. HTTP Request
   ↓
2. Route Handler (routes/index.ts)
   ↓
3. Middleware (auth, validation)
   ↓
4. Controller
   ↓
5. Service (business logic)
   ↓
6. Repository (database)
   ↓
7. Model (Mongoose)
   ↓
8. MongoDB
```

### Response Flow

```
MongoDB → Model → Repository → Service → Controller → Response
```

## Database Schema

### User
- Authentication and profile information
- Role-based access control
- Password hashing with bcrypt

### Post
- User-generated content
- Tag associations
- Author reference

### Comment
- Nested comment support (replies)
- Post and author references
- Parent comment for threading

### Reaction
- User-post relationship
- Unique constraint (one reaction per user per post)

### Tag
- Reusable tags
- Case-insensitive names
- Admin-managed

## Security

### Authentication
- JWT-based authentication
- Token expiration
- Secure password hashing

### Authorization
- Role-based access control (RBAC)
- User/admin roles
- Resource ownership checks

### Input Validation
- Zod schema validation
- Type-safe DTOs
- Sanitized inputs

### Security Headers
- Helmet.js for security headers
- CORS configuration
- Rate limiting

## Error Handling

### Error Types

1. **AppError** - Custom application errors
   - Operational errors
   - Known error scenarios
   - User-friendly messages

2. **System Errors** - Unexpected errors
   - Logged for debugging
   - Generic user message
   - Stack traces in development

### Error Flow

```
Error → Error Handler Middleware → Formatted Response
```

## Logging

- **Winston** logger
- File and console outputs
- Different log levels (error, warn, info, debug)
- Structured logging

## Type Safety

- Full TypeScript implementation
- Type-safe DTOs
- Interface definitions
- Compile-time error checking

## Best Practices

1. **Separation of Concerns** - Each layer has a single responsibility
2. **Dependency Injection** - Services inject repositories
3. **Error Handling** - Centralized error handling
4. **Type Safety** - TypeScript throughout
5. **Validation** - Input validation at controller level
6. **Security** - Authentication and authorization checks
7. **Logging** - Comprehensive logging for debugging

## Future Enhancements

- Redis caching for feed
- WebSocket support for real-time updates
- File upload handling
- Advanced feed algorithms
- Search functionality
- Notification system

---

For more details, see [Development Guide](Development-Guide).
