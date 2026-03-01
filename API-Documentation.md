# API Documentation

Complete API reference for DevCom Social Media API.

**Base URL:** `http://localhost:3000/api`

All endpoints return JSON responses. Authentication is required for most endpoints (indicated by 🔒).

## Authentication

### Register User

Create a new user account.

```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "avatar": "https://example.com/avatars/john-doe.jpg"
}
```

**Request Body:**
- `name` (required): User's full name (min 2 characters)
- `email` (required): Valid email address
- `password` (required): Password (min 6 characters)
- `avatar` (optional): HTTPS URL to user's avatar image

**Response (201):**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_id",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "user",
      "avatar": "https://example.com/avatars/john-doe.jpg"
    },
    "token": "jwt_token_here"
  }
}
```

**Note:** If `avatar` is not provided in the request, it will be `null` in the response.

### Login

Authenticate and get JWT token.

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response (200):**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_id",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "user",
      "avatar": null
    },
    "token": "jwt_token_here"
  }
}
```

**Authentication Header:**

For protected endpoints, include the token:

```http
Authorization: Bearer your_jwt_token_here
```

## Users 🔒

### Get Profile

Get current user's profile.

```http
GET /api/users/profile
Authorization: Bearer {token}
```

**Response (200):**

```json
{
  "success": true,
  "data": {
    "id": "user_id",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user",
    "avatar": "https://cloudinary.com/avatar.jpg",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z",
    "totalThreads": 100,
    "totalLikes": 299,
    "lastUpdatedNameAt": "2024-10-01T00:00:00.000Z",
  }
}
```

### Update Profile

Update current user's profile.

```http
PUT /api/users/profile
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "John Updated"
}
```

### Get All Users

Get list of all users.

```http
GET /api/users
Authorization: Bearer {token}
```

## Posts

### Create Post 🔒

Create a new post.

```http
POST /api/posts
Authorization: Bearer {token}
Content-Type: application/json

{
  "title": "My First Post",
  "content": "This is the content of my post",
  "image_url": "https://example.com/image.jpg",
  "tags": ["technology", "programming"]
}
```

**Response (201):**

```json
{
  "success": true,
  "data": {
    "id": "post_id",
    "title": "My First Post",
    "content": "This is the content of my post",
    "image_url": "https://example.com/image.jpg",
    "tags": [
      {
        "id": "tag_id",
        "name": "technology"
      }
    ],
    "author": {
      "id": "user_id",
      "name": "John Doe",
      "email": "john@example.com",
      "avatar": null
    },
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

### Get All Posts

Get paginated list of posts.

```http
GET /api/posts?page=1&limit=10&userId=101
```

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)
- `userId` (optional): if not userId, it is global feed, otherwise user's feed

### Get Single Post

Get a specific post by ID.

```http
GET /api/posts/:id
```

### Update Post 🔒

Update a post (owner only).

```http
PUT /api/posts/:id
Authorization: Bearer {token}
Content-Type: application/json

{
  "title": "Updated Title",
  "content": "Updated content"
}
```

### Delete Post 🔒

Delete a post (owner only).

```http
DELETE /api/posts/:id
Authorization: Bearer {token}
```

## Comments 🔒

### Create Comment

Create a comment on a post.

```http
POST /api/comments/post/:postId
Authorization: Bearer {token}
Content-Type: application/json

{
  "comment_message": "This is a great post!",
  "parent_comment_id": "optional_parent_comment_id"
}
```

### Get Comments by Post

Get all comments for a post.

```http
GET /api/comments/post/:postId
```

### Get Single Comment

Get a specific comment by ID.

```http
GET /api/comments/:id
```

### Update Comment 🔒

Update a comment (owner only).

```http
PUT /api/comments/:id
Authorization: Bearer {token}
Content-Type: application/json

{
  "comment_message": "Updated comment"
}
```

### Delete Comment 🔒

Delete a comment (owner only).

```http
DELETE /api/comments/:id
Authorization: Bearer {token}
```

## Reactions 🔒

### Toggle Reaction

Like or unlike a post.

```http
POST /api/reactions/post/:postId
Authorization: Bearer {token}
```

**Response (200):**

```json
{
  "success": true,
  "data": {
    "reacted": true,
    "count": 5
  }
}
```

### Get Reaction Count

Get total reaction count for a post.

```http
GET /api/reactions/post/:postId/count
```

**Response (200):**

```json
{
  "success": true,
  "data": {
    "count": 10
  }
}
```

### Check User Reaction 🔒

Check if current user has reacted to a post.

```http
GET /api/reactions/post/:postId/check
Authorization: Bearer {token}
```

## Feed

### Get Global Feed

Get aggregated global feed with engagement metrics.

```http
GET /api/feed?page=1&limit=10
Authorization: Bearer {token}  # Optional
```

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)

**Response (200):**

```json
{
  "success": true,
  "data": {
    "posts": [
      {
        "post": {
          "id": "post_id",
          "title": "Post Title",
          "content": "Post content",
          "author": {...},
          "tags": [...],
          "createdAt": "2024-01-01T00:00:00.000Z"
        },
        "reactionCount": 10,
        "commentCount": 5,
        "userReacted": true
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 100,
      "totalPages": 10
    }
  }
}
```

## Tags

### Get All Tags

Get list of all tags.

```http
GET /api/tags
```

### Get Single Tag

Get a specific tag by ID.

```http
GET /api/tags/:id
```

### Delete Tag 🔒👑

Delete a tag (admin only).

```http
DELETE /api/tags/:id
Authorization: Bearer {token}
```

## Error Responses

All errors follow this format:

```json
{
  "success": false,
  "message": "Error message here"
}
```

**HTTP Status Codes:**
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `409` - Conflict
- `500` - Internal Server Error

## Rate Limiting

API requests are rate-limited to prevent abuse:
- **Window:** 15 minutes (900000ms)
- **Max Requests:** 100 per window

Rate limit headers are included in responses:
- `X-RateLimit-Limit`: Maximum requests allowed
- `X-RateLimit-Remaining`: Remaining requests
- `X-RateLimit-Reset`: Time when limit resets

---

**Legend:**
- 🔒 = Authentication required
- 👑 = Admin only
