# Products API Spec

## Create Product API

Endpoint: `POST /api/stores/:storeId/products`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "name": "Laptop Asus ROG Strix",
  "description": "Laptop gaming dengan performa tinggi untuk gaming dan profesional",
  "price": 15000000,
  "discount_percentage": 10,
  "stock": 25,
  "sku": "LAPTOP-ASUS-001",
  "weight": 2500,
  "category_ids": [1, 3]
}
```

Response Body Success:

```json
{
  "message": "Product created successfully",
  "data": {
    "id": 1,
    "store_id": 1,
    "name": "Laptop Asus ROG Strix",
    "description": "Laptop gaming dengan performa tinggi untuk gaming dan profesional",
    "price": 15000000,
    "discount_percentage": 10,
    "discounted_price": 13500000,
    "stock": 25,
    "sku": "LAPTOP-ASUS-001",
    "weight": 2500,
    "is_active": true,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "SKU already exists or store not found"
}
```

---

## Get All Products (Public)

Endpoint: `GET /api/products`

Query Params:

- search: Search by product name or description (optional)
- category_id: Filter by category ID (optional)
- min_price: Minimum price filter (optional)
- max_price: Maximum price filter (optional)
- store_id: Filter by store ID (optional)
- sort: Sort by (price_asc, price_desc, name_asc, name_desc, created_desc), default created_desc (optional)
- page: Page number, default 1 (optional)
- size: Items per page, default 10 (optional)

Response Body Success:

```json
{
  "meta": {
    "page": 1,
    "size": 10,
    "total": 250,
    "total_pages": 25
  },
  "data": [
    {
      "id": 1,
      "name": "Laptop Asus ROG Strix",
      "description": "Laptop gaming dengan performa tinggi",
      "price": 15000000,
      "discount_percentage": 10,
      "discounted_price": 13500000,
      "stock": 25,
      "is_active": true,
      "image": "laptop-asus-rog.jpg",
      "rating": 4.5,
      "total_reviews": 24,
      "store": {
        "id": 1,
        "name": "Tech Store",
        "rating": 4.3
      },
      "categories": [
        {
          "id": 1,
          "name": "Elektronik"
        },
        {
          "id": 3,
          "name": "Gaming"
        }
      ]
    }
  ]
}
```

---

## Get Products by Store

Endpoint: `GET /api/stores/:storeId/products`

Query Params:

- search: Search by product name or description (optional)
- category_id: Filter by category ID (optional)
- is_active: Filter by active status, default true (optional)
- sort: Sort by (price_asc, price_desc, name_asc, name_desc, created_desc), default created_desc (optional)
- page: Page number, default 1 (optional)
- size: Items per page, default 10 (optional)

Response Body Success:

```json
{
  "meta": {
    "page": 1,
    "size": 10,
    "total": 45,
    "total_pages": 5
  },
  "data": [
    {
      "id": 1,
      "name": "Laptop Asus ROG Strix",
      "description": "Laptop gaming dengan performa tinggi",
      "price": 15000000,
      "discount_percentage": 10,
      "discounted_price": 13500000,
      "stock": 25,
      "sku": "LAPTOP-ASUS-001",
      "weight": 2500,
      "is_active": true,
      "image": "laptop-asus-rog.jpg",
      "rating": 4.5,
      "total_reviews": 24,
      "total_sold": 156,
      "created_at": "2024-01-15T10:30:00Z",
      "categories": [
        {
          "id": 1,
          "name": "Elektronik"
        }
      ]
    }
  ]
}
```

Response Body Error:

```json
{
  "errors": "Store not found"
}
```

---

## Get Single Product

Endpoint: `GET /api/products/:productId`

Response Body Success:

```json
{
  "data": {
    "id": 1,
    "store_id": 1,
    "name": "Laptop Asus ROG Strix",
    "description": "Laptop gaming dengan performa tinggi untuk gaming dan profesional dengan spesifikasi premium",
    "price": 15000000,
    "discount_percentage": 10,
    "discounted_price": 13500000,
    "stock": 25,
    "sku": "LAPTOP-ASUS-001",
    "weight": 2500,
    "is_active": true,
    "images": [
      "laptop-asus-rog-1.jpg",
      "laptop-asus-rog-2.jpg",
      "laptop-asus-rog-3.jpg"
    ],
    "rating": 4.5,
    "total_reviews": 24,
    "total_sold": 156,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "store": {
      "id": 1,
      "name": "Tech Store",
      "address": "Jl. Merdeka No. 10",
      "rating": 4.3,
      "total_products": 150
    },
    "categories": [
      {
        "id": 1,
        "name": "Elektronik"
      },
      {
        "id": 3,
        "name": "Gaming"
      }
    ],
    "variants": [
      {
        "id": 1,
        "name": "RAM",
        "value": "16GB",
        "price_adjustment": 2000000,
        "stock": 10
      },
      {
        "id": 2,
        "name": "RAM",
        "value": "32GB",
        "price_adjustment": 5000000,
        "stock": 5
      }
    ],
    "recent_reviews": [
      {
        "id": 1,
        "user_name": "John Doe",
        "rating": 5,
        "title": "Produk excellent!",
        "description": "Laptop sangat bagus untuk gaming",
        "created_at": "2024-01-10T08:00:00Z"
      }
    ]
  }
}
```

Response Body Error:

```json
{
  "errors": "Product not found"
}
```

---

## Update Product

Endpoint: `PUT /api/stores/:storeId/products/:productId`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "name": "Laptop Asus ROG Strix G15",
  "description": "Laptop gaming terbaru dengan performa maksimal",
  "price": 16000000,
  "discount_percentage": 15,
  "stock": 30,
  "weight": 2600,
  "category_ids": [1, 3, 5]
}
```

Response Body Success:

```json
{
  "message": "Product updated successfully",
  "data": {
    "id": 1,
    "store_id": 1,
    "name": "Laptop Asus ROG Strix G15",
    "description": "Laptop gaming terbaru dengan performa maksimal",
    "price": 16000000,
    "discount_percentage": 15,
    "discounted_price": 13600000,
    "stock": 30,
    "sku": "LAPTOP-ASUS-001",
    "weight": 2600,
    "is_active": true,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T15:45:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "Product not found or unauthorized"
}
```

---

## Update Product Status

Endpoint: `PATCH /api/stores/:storeId/products/:productId/status`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "is_active": false
}
```

Response Body Success:

```json
{
  "message": "Product status updated successfully",
  "data": {
    "id": 1,
    "is_active": false,
    "updated_at": "2024-01-15T16:00:00Z"
  }
}
```

---

## Update Product Stock

Endpoint: `PATCH /api/stores/:storeId/products/:productId/stock`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "stock": 50,
  "operation": "set" // set, add, subtract
}
```

Response Body Success:

```json
{
  "message": "Product stock updated successfully",
  "data": {
    "id": 1,
    "stock": 50,
    "updated_at": "2024-01-15T16:30:00Z"
  }
}
```

---

## Delete Product

Endpoint: `DELETE /api/stores/:storeId/products/:productId`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "message": "Product deleted successfully"
}
```

Response Body Error:

```json
{
  "errors": "Cannot delete product with existing orders"
}
```

---

## Get Product Statistics (Store Owner)

Endpoint: `GET /api/stores/:storeId/products/:productId/statistics`

Headers:

- Authorization: Bearer <token>

Query Params:

- period: daily, weekly, monthly, yearly (default: monthly)

Response Body Success:

```json
{
  "data": {
    "product_id": 1,
    "period": "monthly",
    "total_views": 1250,
    "total_orders": 45,
    "total_sold": 48,
    "revenue": 7200000,
    "average_rating": 4.5,
    "total_reviews": 24,
    "stock_alerts": {
      "current_stock": 5,
      "low_stock_threshold": 10,
      "is_low_stock": true
    },
    "performance": {
      "conversion_rate": 3.6,
      "return_rate": 2.1,
      "wishlist_count": 89
    }
  }
}
```

---

## Bulk Update Products

Endpoint: `PATCH /api/stores/:storeId/products/bulk`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "action": "activate", // activate, deactivate, delete, update_category
  "product_ids": [1, 2, 3],
  "data": {
    // optional, for update actions
    "category_ids": [1, 2]
  }
}
```

Response Body Success:

```json
{
  "message": "3 products updated successfully",
  "data": {
    "updated_count": 3,
    "failed_count": 0,
    "action": "activate"
  }
}
```

---

## Get Featured Products

Endpoint: `GET /api/products/featured`

Query Params:

- limit: Number of products, default 10

Response Body Success:

```json
{
  "data": [
    {
      "id": 1,
      "name": "Laptop Asus ROG Strix",
      "price": 15000000,
      "discounted_price": 13500000,
      "discount_percentage": 10,
      "image": "laptop-asus-rog.jpg",
      "rating": 4.5,
      "total_sold": 156,
      "store": {
        "id": 1,
        "name": "Tech Store"
      }
    }
  ]
}
```
