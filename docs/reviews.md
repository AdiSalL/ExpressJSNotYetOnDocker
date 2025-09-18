# Reviews API Specification

## Overview

This API provides endpoints for managing product reviews based on order items. Users can review multiple items from their orders, and reviews are verified based on actual purchases.

**Base URL:** `/api`

## Authentication

Most endpoints require authentication via Bearer token in the Authorization header:

```
Authorization: Bearer {token}
```

## Data Models

### Review Object

```json
{
  "id": 1,
  "user_id": 1,
  "product_id": 1,
  "order_item_id": 1,
  "rating": 4.5,
  "title": "Great laptop for work",
  "description": "This laptop works perfectly for my daily tasks. Fast performance and good battery life.",
  "is_verified": true,
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

### Review with User & Product Info

```json
{
  "id": 1,
  "rating": 4.5,
  "title": "Great laptop for work",
  "description": "This laptop works perfectly for my daily tasks. Fast performance and good battery life.",
  "is_verified": true,
  "created_at": "2024-01-15T10:30:00Z",
  "user": {
    "id": 1,
    "name": "Adi Salafudin"
  },
  "product": {
    "id": 1,
    "name": "Laptop Asus"
  }
}
```

## Endpoints

### Create Reviews for Order Items

Creates reviews for multiple items from a completed order.

**Endpoint:** `POST /api/orders/{orderId}/reviews`

**Headers:**

- `Authorization: Bearer {token}` (required)
- `Content-Type: application/json`

**Path Parameters:**

- `orderId` (integer, required): Order ID

**Request Body:**

```json
{
  "reviews": [
    {
      "order_item_id": 1,
      "product_id": 1,
      "rating": 4.5,
      "title": "Great laptop for work",
      "description": "This laptop works perfectly for my daily tasks. Fast performance and good battery life."
    },
    {
      "order_item_id": 2,
      "product_id": 2,
      "rating": 5.0,
      "title": "Excellent gaming laptop",
      "description": "Amazing performance for gaming. Highly recommended!"
    }
  ]
}
```

**Request Body Parameters:**

- `reviews` (array, required): Array of review objects
  - `order_item_id` (integer, required): Order item ID being reviewed
  - `product_id` (integer, required): Product ID being reviewed
  - `rating` (decimal, required): Rating from 1.0 to 5.0
  - `title` (string, required): Review title
  - `description` (string, required): Review description

**Response:**

**Success (201 Created):**

```json
{
  "message": "Reviews created successfully",
  "data": [
    {
      "id": 1,
      "user_id": 1,
      "product_id": 1,
      "order_item_id": 1,
      "rating": 4.5,
      "title": "Great laptop for work",
      "description": "This laptop works perfectly for my daily tasks. Fast performance and good battery life.",
      "is_verified": true,
      "created_at": "2024-01-15T10:30:00Z",
      "updated_at": "2024-01-15T10:30:00Z"
    },
    {
      "id": 2,
      "user_id": 1,
      "product_id": 2,
      "order_item_id": 2,
      "rating": 5.0,
      "title": "Excellent gaming laptop",
      "description": "Amazing performance for gaming. Highly recommended!",
      "is_verified": true,
      "created_at": "2024-01-15T10:30:00Z",
      "updated_at": "2024-01-15T10:30:00Z"
    }
  ]
}
```

**Error (400 Bad Request):**

```json
{
  "errors": {
    "reviews": ["At least one review is required"],
    "reviews.0.rating": ["Rating must be between 1.0 and 5.0"],
    "reviews.0.title": ["Title is required"]
  }
}
```

**Error (403 Forbidden):**

```json
{
  "errors": "You can only review items from your completed orders"
}
```

---

### Get Reviews for Product

Retrieves all reviews for a specific product.

**Endpoint:** `GET /api/products/{productId}/reviews`

**Path Parameters:**

- `productId` (integer, required): Product ID

**Query Parameters:**

- `rating` (optional): Filter by minimum rating (e.g., 4.0)
- `verified_only` (optional): Show only verified reviews (true/false)
- `page` (optional): Page number (default: 1)
- `size` (optional): Items per page (default: 10)
- `sort` (optional): Sort order (newest, oldest, rating_high, rating_low)

**Response:**

**Success (200 OK):**

```json
{
  "meta": {
    "page": 1,
    "size": 10,
    "total": 25,
    "total_pages": 3,
    "average_rating": 4.2,
    "rating_distribution": {
      "5": 10,
      "4": 8,
      "3": 5,
      "2": 1,
      "1": 1
    }
  },
  "data": [
    {
      "id": 1,
      "rating": 4.5,
      "title": "Great laptop for work",
      "description": "This laptop works perfectly for my daily tasks. Fast performance and good battery life.",
      "is_verified": true,
      "created_at": "2024-01-15T10:30:00Z",
      "user": {
        "id": 1,
        "name": "Adi S."
      }
    },
    {
      "id": 2,
      "rating": 5.0,
      "title": "Excellent gaming laptop",
      "description": "Amazing performance for gaming. Highly recommended!",
      "is_verified": true,
      "created_at": "2024-01-14T15:20:00Z",
      "user": {
        "id": 2,
        "name": "Budi P."
      }
    }
  ]
}
```

---

### Get User's Reviews

Retrieves all reviews created by the authenticated user.

**Endpoint:** `GET /api/users/reviews`

**Headers:**

- `Authorization: Bearer {token}` (required)

**Query Parameters:**

- `product_id` (optional): Filter by product ID
- `rating` (optional): Filter by rating
- `page` (optional): Page number (default: 1)
- `size` (optional): Items per page (default: 10)

**Response:**

**Success (200 OK):**

```json
{
  "meta": {
    "page": 1,
    "size": 10,
    "total": 15,
    "total_pages": 2
  },
  "data": [
    {
      "id": 1,
      "product_id": 1,
      "order_item_id": 1,
      "rating": 4.5,
      "title": "Great laptop for work",
      "description": "This laptop works perfectly for my daily tasks. Fast performance and good battery life.",
      "is_verified": true,
      "created_at": "2024-01-15T10:30:00Z",
      "updated_at": "2024-01-15T10:30:00Z",
      "product": {
        "id": 1,
        "name": "Laptop Asus"
      }
    }
  ]
}
```

---

### Get Reviewable Order Items

Retrieves order items that can be reviewed by the user.

**Endpoint:** `GET /api/orders/{orderId}/reviewable-items`

**Headers:**

- `Authorization: Bearer {token}` (required)

**Path Parameters:**

- `orderId` (integer, required): Order ID

**Response:**

**Success (200 OK):**

```json
{
  "data": [
    {
      "order_item_id": 1,
      "product_id": 1,
      "product_name": "Laptop Asus",
      "variant_name": "RAM 8GB",
      "quantity": 2,
      "unit_price": 15000000,
      "can_review": true,
      "already_reviewed": false
    },
    {
      "order_item_id": 2,
      "product_id": 2,
      "product_name": "Laptop Lenovo",
      "variant_name": null,
      "quantity": 1,
      "unit_price": 12000000,
      "can_review": true,
      "already_reviewed": true,
      "review_id": 2
    }
  ]
}
```

**Error (403 Forbidden):**

```json
{
  "errors": "Order must be delivered before items can be reviewed"
}
```

---

### Update Review

Updates an existing review created by the user.

**Endpoint:** `PUT /api/reviews/{reviewId}`

**Headers:**

- `Authorization: Bearer {token}` (required)
- `Content-Type: application/json`

**Path Parameters:**

- `reviewId` (integer, required): Review ID

**Request Body:**

```json
{
  "rating": 5.0,
  "title": "Updated: Excellent laptop for work",
  "description": "After using it for a month, I can say this laptop exceeds my expectations. Great build quality and performance."
}
```

**Request Body Parameters:**

- `rating` (decimal, required): Rating from 1.0 to 5.0
- `title` (string, required): Review title
- `description` (string, required): Review description

**Response:**

**Success (200 OK):**

```json
{
  "message": "Review updated successfully",
  "data": {
    "id": 1,
    "user_id": 1,
    "product_id": 1,
    "order_item_id": 1,
    "rating": 5.0,
    "title": "Updated: Excellent laptop for work",
    "description": "After using it for a month, I can say this laptop exceeds my expectations. Great build quality and performance.",
    "is_verified": true,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-16T14:20:00Z"
  }
}
```

**Error (404 Not Found):**

```json
{
  "errors": "Review not found"
}
```

**Error (403 Forbidden):**

```json
{
  "errors": "You can only update your own reviews"
}
```

---

### Delete Review

Deletes a review created by the user.

**Endpoint:** `DELETE /api/reviews/{reviewId}`

**Headers:**

- `Authorization: Bearer {token}` (required)

**Path Parameters:**

- `reviewId` (integer, required): Review ID

**Response:**

**Success (200 OK):**

```json
{
  "message": "Review deleted successfully"
}
```

**Error (404 Not Found):**

```json
{
  "errors": "Review not found"
}
```

**Error (403 Forbidden):**

```json
{
  "errors": "You can only delete your own reviews"
}
```

---

### Get Store Reviews

Retrieves all reviews for products in a specific store.

**Endpoint:** `GET /api/stores/{storeId}/reviews`

**Path Parameters:**

- `storeId` (integer, required): Store ID

**Query Parameters:**

- `rating` (optional): Filter by minimum rating
- `verified_only` (optional): Show only verified reviews (true/false)
- `page` (optional): Page number (default: 1)
- `size` (optional): Items per page (default: 10)
- `sort` (optional): Sort order (newest, oldest, rating_high, rating_low)

**Response:**

**Success (200 OK):**

```json
{
  "meta": {
    "page": 1,
    "size": 10,
    "total": 50,
    "total_pages": 5,
    "average_rating": 4.3,
    "total_reviews": 50,
    "rating_distribution": {
      "5": 20,
      "4": 15,
      "3": 10,
      "2": 3,
      "1": 2
    }
  },
  "data": [
    {
      "id": 1,
      "rating": 4.5,
      "title": "Great laptop for work",
      "description": "This laptop works perfectly for my daily tasks.",
      "is_verified": true,
      "created_at": "2024-01-15T10:30:00Z",
      "user": {
        "id": 1,
        "name": "Adi S."
      },
      "product": {
        "id": 1,
        "name": "Laptop Asus"
      }
    }
  ]
}
```

---

### Get Review Statistics

Retrieves review statistics for a product or store.

**Endpoint:** `GET /api/products/{productId}/reviews/stats`

**Path Parameters:**

- `productId` (integer, required): Product ID

**Response:**

**Success (200 OK):**

```json
{
  "data": {
    "total_reviews": 25,
    "average_rating": 4.2,
    "verified_reviews": 20,
    "rating_distribution": {
      "5": 10,
      "4": 8,
      "3": 5,
      "2": 1,
      "1": 1
    },
    "percentage_distribution": {
      "5": 40.0,
      "4": 32.0,
      "3": 20.0,
      "2": 4.0,
      "1": 4.0
    }
  }
}
```

## Review Rules & Validation

### Rating Rules

- Rating must be between 1.0 and 5.0
- Decimals are allowed (e.g., 4.5)
- Required field

### Review Eligibility

- Users can only review products from their **delivered** orders
- Each order item can only be reviewed **once**
- Reviews are automatically marked as **verified** for purchased items

### Content Guidelines

- Title: 5-100 characters, required
- Description: 10-1000 characters, required
- No profanity or inappropriate content

### Review Management

- Users can **update** their own reviews within 30 days
- Users can **delete** their own reviews
- Store owners can **view** all reviews but cannot modify them

## Error Codes

| Status Code | Description                              |
| ----------- | ---------------------------------------- |
| 200         | Success                                  |
| 201         | Created                                  |
| 400         | Bad Request - Invalid input data         |
| 401         | Unauthorized - Invalid or missing token  |
| 403         | Forbidden - Insufficient permissions     |
| 404         | Not Found - Resource doesn't exist       |
| 422         | Unprocessable Entity - Validation errors |
| 500         | Internal Server Error                    |

## Business Logic

### Review Verification

- Reviews are marked `is_verified: true` when created from actual order items
- Verified reviews carry more weight in average rating calculations
- Only verified purchases can leave reviews

### Rating Calculations

- Product average rating is calculated from all reviews
- Store average rating is calculated from all product reviews in the store
- Rating distribution shows count and percentage for each star level

### Review Timing

- Reviews can only be created after order is **delivered**
- Users have unlimited time to review after delivery
- Updates are allowed within 30 days of creation

## Notes

1. **Privacy**: User names are partially masked in public reviews (e.g., "Adi S.")
2. **Moderation**: Content is automatically screened for inappropriate language
3. **Timestamps**: All timestamps are in ISO 8601 format (UTC)
4. **Rate Limiting**: API calls are limited to 100 requests per minute per user
5. **Bulk Reviews**: Users can review multiple items from the same order in a single request
