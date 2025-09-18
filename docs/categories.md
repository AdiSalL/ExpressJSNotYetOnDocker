# Categories API Spec

## Create Category

Endpoint: `POST /api/stores/:storeId/categories`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "name": "Elektronik",
  "description": "Kategori untuk produk elektronik dan gadget"
}
```

Response Body Success:

```json
{
  "message": "Category created successfully",
  "data": {
    "id": 1,
    "store_id": 1,
    "name": "Elektronik",
    "description": "Kategori untuk produk elektronik dan gadget",
    "is_active": true,
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "Category already exists in this store"
}
```

---

## Get All Categories of a Store

Endpoint: `GET /api/stores/:storeId/categories`

Query Params:

- search: Search by category name (optional)
- is_active: Filter by active status, default true (optional)
- page: Page number, default 1 (optional)
- size: Items per page, default 10 (optional)

Response Body Success:

```json
{
  "meta": {
    "page": 1,
    "size": 10,
    "total": 5,
    "total_pages": 1
  },
  "data": [
    {
      "id": 1,
      "store_id": 1,
      "name": "Elektronik",
      "description": "Kategori untuk produk elektronik dan gadget",
      "is_active": true,
      "total_products": 25,
      "created_at": "2024-01-15T10:30:00Z"
    },
    {
      "id": 2,
      "store_id": 1,
      "name": "Fashion",
      "description": "Kategori untuk produk fashion dan aksesoris",
      "is_active": true,
      "total_products": 18,
      "created_at": "2024-01-14T09:15:00Z"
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

## Get Single Category

Endpoint: `GET /api/stores/:storeId/categories/:categoryId`

Response Body Success:

```json
{
  "data": {
    "id": 1,
    "store_id": 1,
    "name": "Elektronik",
    "description": "Kategori untuk produk elektronik dan gadget",
    "is_active": true,
    "total_products": 25,
    "created_at": "2024-01-15T10:30:00Z",
    "products": [
      {
        "id": 1,
        "name": "iPhone 15 Pro",
        "price": 20000000,
        "stock": 5,
        "is_active": true
      },
      {
        "id": 2,
        "name": "Samsung Galaxy S24",
        "price": 15000000,
        "stock": 8,
        "is_active": true
      }
    ]
  }
}
```

Response Body Error:

```json
{
  "errors": "Category not found"
}
```

---

## Update Category

Endpoint: `PUT /api/stores/:storeId/categories/:categoryId`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "name": "Elektronik & Gadget",
  "description": "Kategori untuk produk elektronik, gadget, dan aksesoris teknologi"
}
```

Response Body Success:

```json
{
  "message": "Category updated successfully",
  "data": {
    "id": 1,
    "store_id": 1,
    "name": "Elektronik & Gadget",
    "description": "Kategori untuk produk elektronik, gadget, dan aksesoris teknologi",
    "is_active": true,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T14:45:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "Category not found or unauthorized"
}
```

---

## Update Category Status (Activate/Deactivate)

Endpoint: `PATCH /api/stores/:storeId/categories/:categoryId/status`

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
  "message": "Category status updated successfully",
  "data": {
    "id": 1,
    "is_active": false,
    "updated_at": "2024-01-15T15:00:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "Cannot deactivate category with active products"
}
```

---

## Delete Category

Endpoint: `DELETE /api/stores/:storeId/categories/:categoryId`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "message": "Category deleted successfully"
}
```

Response Body Error:

```json
{
  "errors": "Cannot delete category with existing products"
}
```

---

## Get Categories with Product Count

Endpoint: `GET /api/stores/:storeId/categories/stats`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "data": [
    {
      "id": 1,
      "name": "Elektronik",
      "total_products": 25,
      "active_products": 22,
      "inactive_products": 3,
      "total_orders": 150,
      "revenue": 45000000
    },
    {
      "id": 2,
      "name": "Fashion",
      "total_products": 18,
      "active_products": 15,
      "inactive_products": 3,
      "total_orders": 89,
      "revenue": 12500000
    }
  ]
}
```

---

## Bulk Update Categories

Endpoint: `PATCH /api/stores/:storeId/categories/bulk`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "action": "activate", // activate, deactivate, delete
  "category_ids": [1, 2, 3]
}
```

Response Body Success:

```json
{
  "message": "3 categories updated successfully",
  "data": {
    "updated_count": 3,
    "failed_count": 0,
    "action": "activate"
  }
}
```

Response Body Error:

```json
{
  "errors": "Some categories could not be updated",
  "details": {
    "updated_count": 2,
    "failed_count": 1,
    "failed_categories": [
      {
        "id": 3,
        "reason": "Category has active products"
      }
    ]
  }
}
```

---

## Get Popular Categories (Public)

Endpoint: `GET /api/stores/:storeId/categories/popular`

Query Params:

- limit: Number of categories to return, default 5

Response Body Success:

```json
{
  "data": [
    {
      "id": 1,
      "name": "Elektronik",
      "total_products": 25,
      "total_orders": 150,
      "popularity_score": 8.5
    },
    {
      "id": 2,
      "name": "Fashion",
      "total_products": 18,
      "total_orders": 89,
      "popularity_score": 7.2
    }
  ]
}
```
