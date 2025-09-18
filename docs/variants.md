# Product Variants API Specification

## Overview

This API provides endpoints for managing product variants within stores. Store owners can create multiple variants for their products with different specifications, prices, and stock levels.

**Base URL:** `/api`

## Authentication

Most endpoints require authentication via Bearer token in the Authorization header:

```
Authorization: Bearer {token}
```

## Data Models

### Variant Object

```json
{
  "id": 1,
  "product_id": 1,
  "name": "16GB RAM",
  "value": "16GB",
  "price_adjustment": 2000000,
  "stock": 50,
  "sku": "ASUS-LAPTOP-16GB",
  "is_active": true
}
```

### Product with Variants

```json
{
  "id": 1,
  "store_id": 1,
  "name": "Laptop Asus",
  "description": "High-performance laptop",
  "price": 15000000,
  "discount_percentage": 10,
  "stock": 100,
  "sku": "ASUS-LAPTOP-BASE",
  "weight": 2.5,
  "is_active": true,
  "variants": [
    {
      "id": 1,
      "name": "RAM",
      "value": "8GB",
      "price_adjustment": 0,
      "stock": 30,
      "sku": "ASUS-LAPTOP-8GB",
      "is_active": true
    },
    {
      "id": 2,
      "name": "RAM",
      "value": "16GB",
      "price_adjustment": 2000000,
      "stock": 20,
      "sku": "ASUS-LAPTOP-16GB",
      "is_active": true
    }
  ]
}
```

## Endpoints

### Create Product Variant

Creates a new variant for a specific product.

**Endpoint:** `POST /api/stores/{storeId}/products/{productId}/variants`

**Headers:**

- `Authorization: Bearer {token}` (required)
- `Content-Type: application/json`

**Path Parameters:**

- `storeId` (integer, required): Store ID
- `productId` (integer, required): Product ID

**Request Body:**

```json
{
  "name": "RAM",
  "value": "16GB",
  "price_adjustment": 2000000,
  "stock": 50,
  "sku": "ASUS-LAPTOP-16GB"
}
```

**Request Body Parameters:**

- `name` (string, required): Variant attribute name (e.g., "RAM", "Storage", "Color")
- `value` (string, required): Variant value (e.g., "16GB", "512GB SSD", "Black")
- `price_adjustment` (integer, required): Price difference from base product price
- `stock` (integer, required): Stock quantity for this variant
- `sku` (string, optional): Unique SKU for this variant

**Response:**

**Success (201 Created):**

```json
{
  "message": "Variant created successfully",
  "data": {
    "id": 1,
    "product_id": 1,
    "name": "RAM",
    "value": "16GB",
    "price_adjustment": 2000000,
    "stock": 50,
    "sku": "ASUS-LAPTOP-16GB",
    "is_active": true,
    "final_price": 17000000
  }
}
```

**Error (400 Bad Request):**

```json
{
  "errors": {
    "name": ["Variant name is required"],
    "value": ["Variant value is required"],
    "stock": ["Stock must be a positive number"]
  }
}
```

**Error (401 Unauthorized):**

```json
{
  "errors": "Unauthorized"
}
```

---

### Create Multiple Variants

Creates multiple variants for a product in a single request.

**Endpoint:** `POST /api/stores/{storeId}/products/{productId}/variants/bulk`

**Headers:**

- `Authorization: Bearer {token}` (required)
- `Content-Type: application/json`

**Path Parameters:**

- `storeId` (integer, required): Store ID
- `productId` (integer, required): Product ID

**Request Body:**

```json
{
  "variants": [
    {
      "name": "RAM",
      "value": "8GB",
      "price_adjustment": 0,
      "stock": 30,
      "sku": "ASUS-LAPTOP-8GB"
    },
    {
      "name": "RAM",
      "value": "16GB",
      "price_adjustment": 2000000,
      "stock": 20,
      "sku": "ASUS-LAPTOP-16GB"
    },
    {
      "name": "RAM",
      "value": "32GB",
      "price_adjustment": 5000000,
      "stock": 10,
      "sku": "ASUS-LAPTOP-32GB"
    }
  ]
}
```

**Response:**

**Success (201 Created):**

```json
{
  "message": "3 variants created successfully",
  "data": [
    {
      "id": 1,
      "product_id": 1,
      "name": "RAM",
      "value": "8GB",
      "price_adjustment": 0,
      "stock": 30,
      "sku": "ASUS-LAPTOP-8GB",
      "is_active": true,
      "final_price": 15000000
    },
    {
      "id": 2,
      "product_id": 1,
      "name": "RAM",
      "value": "16GB",
      "price_adjustment": 2000000,
      "stock": 20,
      "sku": "ASUS-LAPTOP-16GB",
      "is_active": true,
      "final_price": 17000000
    },
    {
      "id": 3,
      "product_id": 1,
      "name": "RAM",
      "value": "32GB",
      "price_adjustment": 5000000,
      "stock": 10,
      "sku": "ASUS-LAPTOP-32GB",
      "is_active": true,
      "final_price": 20000000
    }
  ]
}
```

---

### Get All Product Variants

Retrieves all variants for a specific product.

**Endpoint:** `GET /api/stores/{storeId}/products/{productId}/variants`

**Path Parameters:**

- `storeId` (integer, required): Store ID
- `productId` (integer, required): Product ID

**Query Parameters:**

- `include_inactive` (optional): Include inactive variants (true/false, default: false)
- `sort` (optional): Sort order (name, price, stock, created_at)

**Response:**

**Success (200 OK):**

```json
{
  "data": [
    {
      "id": 1,
      "product_id": 1,
      "name": "RAM",
      "value": "8GB",
      "price_adjustment": 0,
      "stock": 30,
      "sku": "ASUS-LAPTOP-8GB",
      "is_active": true,
      "final_price": 15000000
    },
    {
      "id": 2,
      "product_id": 1,
      "name": "RAM",
      "value": "16GB",
      "price_adjustment": 2000000,
      "stock": 20,
      "sku": "ASUS-LAPTOP-16GB",
      "is_active": true,
      "final_price": 17000000
    }
  ]
}
```

---

### Get Product with Variants

Retrieves a product with all its variants.

**Endpoint:** `GET /api/stores/{storeId}/products/{productId}?include_variants=true`

**Path Parameters:**

- `storeId` (integer, required): Store ID
- `productId` (integer, required): Product ID

**Query Parameters:**

- `include_variants` (required): Must be true to include variants

**Response:**

**Success (200 OK):**

```json
{
  "data": {
    "id": 1,
    "store_id": 1,
    "name": "Laptop Asus",
    "description": "High-performance laptop",
    "price": 15000000,
    "discount_percentage": 10,
    "stock": 100,
    "sku": "ASUS-LAPTOP-BASE",
    "weight": 2.5,
    "is_active": true,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "variants": [
      {
        "id": 1,
        "name": "RAM",
        "value": "8GB",
        "price_adjustment": 0,
        "stock": 30,
        "sku": "ASUS-LAPTOP-8GB",
        "is_active": true,
        "final_price": 15000000,
        "discounted_price": 13500000
      },
      {
        "id": 2,
        "name": "RAM",
        "value": "16GB",
        "price_adjustment": 2000000,
        "stock": 20,
        "sku": "ASUS-LAPTOP-16GB",
        "is_active": true,
        "final_price": 17000000,
        "discounted_price": 15300000
      }
    ]
  }
}
```

---

### Get Single Variant

Retrieves details of a specific variant.

**Endpoint:** `GET /api/stores/{storeId}/products/{productId}/variants/{variantId}`

**Path Parameters:**

- `storeId` (integer, required): Store ID
- `productId` (integer, required): Product ID
- `variantId` (integer, required): Variant ID

**Response:**

**Success (200 OK):**

```json
{
  "data": {
    "id": 2,
    "product_id": 1,
    "name": "RAM",
    "value": "16GB",
    "price_adjustment": 2000000,
    "stock": 20,
    "sku": "ASUS-LAPTOP-16GB",
    "is_active": true,
    "final_price": 17000000,
    "discounted_price": 15300000
  }
}
```

**Error (404 Not Found):**

```json
{
  "errors": "Variant not found or unauthorized"
}
```

---

### Update Product Variant

Updates an existing product variant.

**Endpoint:** `PUT /api/stores/{storeId}/products/{productId}/variants/{variantId}`

**Headers:**

- `Authorization: Bearer {token}` (required)
- `Content-Type: application/json`

**Path Parameters:**

- `storeId` (integer, required): Store ID
- `productId` (integer, required): Product ID
- `variantId` (integer, required): Variant ID

**Request Body:**

```json
{
  "name": "RAM",
  "value": "32GB",
  "price_adjustment": 5000000,
  "stock": 15,
  "sku": "ASUS-LAPTOP-32GB",
  "is_active": true
}
```

**Response:**

**Success (200 OK):**

```json
{
  "message": "Variant updated successfully",
  "data": {
    "id": 2,
    "product_id": 1,
    "name": "RAM",
    "value": "32GB",
    "price_adjustment": 5000000,
    "stock": 15,
    "sku": "ASUS-LAPTOP-32GB",
    "is_active": true,
    "final_price": 20000000
  }
}
```

**Error (404 Not Found):**

```json
{
  "errors": "Variant not found or unauthorized"
}
```

---

### Update Multiple Variants

Updates multiple variants in a single request.

**Endpoint:** `PUT /api/stores/{storeId}/products/{productId}/variants/bulk`

**Headers:**

- `Authorization: Bearer {token}` (required)
- `Content-Type: application/json`

**Request Body:**

```json
{
  "variants": [
    {
      "id": 1,
      "stock": 25,
      "is_active": true
    },
    {
      "id": 2,
      "price_adjustment": 2500000,
      "stock": 18
    }
  ]
}
```

**Response:**

**Success (200 OK):**

```json
{
  "message": "2 variants updated successfully",
  "data": [
    {
      "id": 1,
      "product_id": 1,
      "name": "RAM",
      "value": "8GB",
      "price_adjustment": 0,
      "stock": 25,
      "sku": "ASUS-LAPTOP-8GB",
      "is_active": true
    },
    {
      "id": 2,
      "product_id": 1,
      "name": "RAM",
      "value": "16GB",
      "price_adjustment": 2500000,
      "stock": 18,
      "sku": "ASUS-LAPTOP-16GB",
      "is_active": true
    }
  ]
}
```

---

### Delete Product Variant

Deletes a specific product variant.

**Endpoint:** `DELETE /api/stores/{storeId}/products/{productId}/variants/{variantId}`

**Headers:**

- `Authorization: Bearer {token}` (required)

**Path Parameters:**

- `storeId` (integer, required): Store ID
- `productId` (integer, required): Product ID
- `variantId` (integer, required): Variant ID

**Response:**

**Success (200 OK):**

```json
{
  "message": "Variant deleted successfully",
  "data": "OK"
}
```

**Error (400 Bad Request):**

```json
{
  "errors": "Cannot delete variant with pending orders"
}
```

**Error (404 Not Found):**

```json
{
  "errors": "Variant not found or unauthorized"
}
```

---

### Toggle Variant Status

Activates or deactivates a product variant.

**Endpoint:** `PATCH /api/stores/{storeId}/products/{productId}/variants/{variantId}/toggle`

**Headers:**

- `Authorization: Bearer {token}` (required)

**Response:**

**Success (200 OK):**

```json
{
  "message": "Variant status updated successfully",
  "data": {
    "id": 2,
    "is_active": false,
    "updated_at": "2024-01-15T12:00:00Z"
  }
}
```

---

### Get Variants by Attribute

Retrieves all variants grouped by attribute name.

**Endpoint:** `GET /api/stores/{storeId}/products/{productId}/variants/grouped`

**Response:**

**Success (200 OK):**

```json
{
  "data": {
    "RAM": [
      {
        "id": 1,
        "value": "8GB",
        "price_adjustment": 0,
        "stock": 30,
        "is_active": true,
        "final_price": 15000000
      },
      {
        "id": 2,
        "value": "16GB",
        "price_adjustment": 2000000,
        "stock": 20,
        "is_active": true,
        "final_price": 17000000
      }
    ],
    "Storage": [
      {
        "id": 3,
        "value": "256GB SSD",
        "price_adjustment": 0,
        "stock": 25,
        "is_active": true,
        "final_price": 15000000
      },
      {
        "id": 4,
        "value": "512GB SSD",
        "price_adjustment": 1500000,
        "stock": 15,
        "is_active": true,
        "final_price": 16500000
      }
    ]
  }
}
```

## Business Rules & Validation

### Variant Creation Rules

- Each variant must have a unique combination of `name` and `value` within a product
- SKU must be unique across all variants in the store (if provided)
- `price_adjustment` can be negative (discount) or positive (premium)
- Stock must be a non-negative integer

### Stock Management

- Variant stock is independent of product base stock
- Orders will reduce variant stock automatically
- When variant stock reaches 0, it becomes unavailable for purchase

### Price Calculation

- `final_price = product.price + variant.price_adjustment`
- If product has discount: `discounted_price = final_price * (1 - discount_percentage/100)`

### Variant Status

- Inactive variants are hidden from public product listings
- Existing orders with inactive variants remain valid
- Store owners can reactivate variants anytime

## Error Codes

| Status Code | Description                              |
| ----------- | ---------------------------------------- |
| 200         | Success                                  |
| 201         | Created                                  |
| 400         | Bad Request - Invalid input data         |
| 401         | Unauthorized - Invalid or missing token  |
| 403         | Forbidden - Insufficient permissions     |
| 404         | Not Found - Resource doesn't exist       |
| 409         | Conflict - Duplicate variant combination |
| 422         | Unprocessable Entity - Validation errors |
| 500         | Internal Server Error                    |

## Use Cases

### Common Variant Types

1. **RAM Variants**: "8GB", "16GB", "32GB"
2. **Storage Variants**: "256GB SSD", "512GB SSD", "1TB SSD"
3. **Color Variants**: "Black", "White", "Silver"
4. **Size Variants**: "S", "M", "L", "XL"

### Pricing Strategies

- **Premium Variants**: Higher specs with positive price adjustment
- **Base Variants**: Standard specs with zero price adjustment
- **Clearance Variants**: Discounted with negative price adjustment

## Notes

1. **SKU Generation**: If not provided, SKUs are auto-generated using product SKU + variant value
2. **Inventory Tracking**: Each variant maintains separate stock levels
3. **Order Integration**: Orders reference specific variant IDs for accurate fulfillment
4. **Search Integration**: Variants are indexed for product search functionality
5. **Performance**: Use grouped endpoint for efficient variant display on product pages
