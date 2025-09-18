# Stores API Spec

## Create Store API

Endpoint: `POST /api/stores`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "name": "Toko Adi",
  "address": "Jl. Merdeka No. 10, Jakarta Pusat",
  "email": "tokoadi@gmail.com",
  "phone": "081010101010",
  "description": "Toko elektronik terlengkap dan terpercaya"
}
```

Response Body Success:

```json
{
  "message": "Store created successfully",
  "data": {
    "id": 1,
    "user_id": 1,
    "name": "Toko Adi",
    "address": "Jl. Merdeka No. 10, Jakarta Pusat",
    "email": "tokoadi@gmail.com",
    "phone": "081010101010",
    "description": "Toko elektronik terlengkap dan terpercaya",
    "is_active": true,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "Email already registered for store"
}
```

---

## Get All Stores (with pagination & search)

Endpoint: `GET /api/stores`

Query Params:

- search: Search by store name or description (optional)
- page: Page number, default 1 (optional)
- size: Items per page, default 10 (optional)
- is_active: Filter by active status, default true (optional)

Response Body Success:

```json
{
  "meta": {
    "page": 1,
    "size": 10,
    "total": 25,
    "total_pages": 3
  },
  "data": [
    {
      "id": 1,
      "name": "Toko Adi",
      "address": "Jl. Merdeka No. 10, Jakarta Pusat",
      "email": "tokoadi@gmail.com",
      "phone": "081010101010",
      "description": "Toko elektronik terlengkap dan terpercaya",
      "is_active": true,
      "total_products": 150,
      "rating": 4.5,
      "created_at": "2024-01-15T10:30:00Z"
    },
    {
      "id": 2,
      "name": "Toko Budi",
      "address": "Jl. Sudirman No. 5, Jakarta Selatan",
      "email": "tokobudi@gmail.com",
      "phone": "081020202020",
      "description": "Fashion store dengan koleksi terbaru",
      "is_active": true,
      "total_products": 89,
      "rating": 4.2,
      "created_at": "2024-01-14T09:15:00Z"
    }
  ]
}
```

---

## Get Store by ID

Endpoint: `GET /api/stores/:id`

Response Body Success:

```json
{
  "data": {
    "id": 1,
    "user_id": 1,
    "name": "Toko Adi",
    "address": "Jl. Merdeka No. 10, Jakarta Pusat",
    "email": "tokoadi@gmail.com",
    "phone": "081010101010",
    "description": "Toko elektronik terlengkap dan terpercaya",
    "is_active": true,
    "total_products": 150,
    "total_orders": 1250,
    "rating": 4.5,
    "total_reviews": 320,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "owner": {
      "id": 1,
      "name": "Adi Pratama",
      "email": "adi@gmail.com"
    }
  }
}
```

Response Body Error:

```json
{
  "errors": "Store not found"
}
```

---

## Get My Store (for store owner)

Endpoint: `GET /api/stores/me`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "data": {
    "id": 1,
    "user_id": 1,
    "name": "Toko Adi",
    "address": "Jl. Merdeka No. 10, Jakarta Pusat",
    "email": "tokoadi@gmail.com",
    "phone": "081010101010",
    "description": "Toko elektronik terlengkap dan terpercaya",
    "is_active": true,
    "total_products": 150,
    "total_orders": 1250,
    "total_revenue": 125000000,
    "rating": 4.5,
    "total_reviews": 320,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "You don't have any store registered"
}
```

---

## Update Store

Endpoint: `PUT /api/stores/:id`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "name": "Toko Adi Electronics",
  "address": "Jl. Merdeka No. 20, Jakarta Pusat",
  "email": "tokoadi_electronics@gmail.com",
  "phone": "081010101011",
  "description": "Toko elektronik dan gadget terlengkap dengan pelayanan terbaik"
}
```

Response Body Success:

```json
{
  "message": "Store updated successfully",
  "data": {
    "id": 1,
    "user_id": 1,
    "name": "Toko Adi Electronics",
    "address": "Jl. Merdeka No. 20, Jakarta Pusat",
    "email": "tokoadi_electronics@gmail.com",
    "phone": "081010101011",
    "description": "Toko elektronik dan gadget terlengkap dengan pelayanan terbaik",
    "is_active": true,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T14:45:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "Store not found or unauthorized"
}
```

---

## Update Store Status (Activate/Deactivate)

Endpoint: `PATCH /api/stores/:id/status`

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
  "message": "Store status updated successfully",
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
  "errors": "Store not found or unauthorized"
}
```

---

## Delete Store

Endpoint: `DELETE /api/stores/:id`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "message": "Store deleted successfully"
}
```

Response Body Error:

```json
{
  "errors": "Cannot delete store with active products or orders"
}
```

---

## Get Store Statistics (for store owner)

Endpoint: `GET /api/stores/:id/statistics`

Headers:

- Authorization: Bearer <token>

Query Params:

- period: daily, weekly, monthly, yearly (default: monthly)

Response Body Success:

```json
{
  "data": {
    "store_id": 1,
    "period": "monthly",
    "total_products": 150,
    "active_products": 145,
    "total_orders": 85,
    "pending_orders": 5,
    "completed_orders": 75,
    "cancelled_orders": 5,
    "total_revenue": 12500000,
    "total_customers": 68,
    "average_rating": 4.5,
    "total_reviews": 45,
    "top_products": [
      {
        "id": 15,
        "name": "iPhone 15 Pro",
        "total_sold": 12,
        "revenue": 2400000
      },
      {
        "id": 23,
        "name": "Samsung Galaxy S24",
        "total_sold": 8,
        "revenue": 1600000
      }
    ]
  }
}
```

Response Body Error:

```json
{
  "errors": "Store not found or unauthorized"
}
```
