# Orders API Spec

## Create Order

Endpoint: `POST /api/orders`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "store_id": 1,
  "items": [
    {
      "product_id": 1,
      "variant_id": 2,
      "quantity": 2,
      "unit_price": 15000000
    },
    {
      "product_id": 3,
      "variant_id": null,
      "quantity": 1,
      "unit_price": 12000000
    }
  ],
  "subtotal": 42000000,
  "discount_amount": 500000,
  "total_amount": 41500000,
  "payment": 41500000,
  "notes": "Mohon dikemas dengan aman"
}
```

Response Body Success:

```json
{
  "message": "Order created successfully",
  "data": {
    "id": 1,
    "user_id": 1,
    "store_id": 1,
    "order_number": "ORD-20240115-001",
    "subtotal": 42000000,
    "discount_amount": 500000,
    "total_amount": 41500000,
    "payment": 41500000,
    "notes": "Mohon dikemas dengan aman",
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "items": [
      {
        "id": 1,
        "order_id": 1,
        "product_id": 1,
        "variant_id": 2,
        "product_name": "Laptop Asus",
        "variant_name": "RAM 8GB",
        "quantity": 2,
        "unit_price": 15000000,
        "total_price": 30000000
      },
      {
        "id": 2,
        "order_id": 1,
        "product_id": 3,
        "variant_id": null,
        "product_name": "Mouse Gaming",
        "variant_name": null,
        "quantity": 1,
        "unit_price": 12000000,
        "total_price": 12000000
      }
    ]
  }
}
```

Response Body Error:

```json
{
  "errors": "Store not found or insufficient stock"
}
```

---

## Get User Orders

Endpoint: `GET /api/orders`

Headers:

- Authorization: Bearer <token>

Query Params:

- store_id: Filter by store ID (optional)
- page: Page number, default 1 (optional)
- size: Items per page, default 10 (optional)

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
      "order_number": "ORD-20240115-001",
      "store_id": 1,
      "subtotal": 42000000,
      "discount_amount": 500000,
      "total_amount": 41500000,
      "payment": 41500000,
      "notes": "Mohon dikemas dengan aman",
      "items_count": 2,
      "created_at": "2024-01-15T10:30:00Z",
      "store": {
        "id": 1,
        "name": "Tech Store"
      }
    }
  ]
}
```

---

## Get Order Details

Endpoint: `GET /api/orders/:orderId`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "data": {
    "id": 1,
    "user_id": 1,
    "store_id": 1,
    "order_number": "ORD-20240115-001",
    "subtotal": 42000000,
    "discount_amount": 500000,
    "total_amount": 41500000,
    "payment": 41500000,
    "notes": "Mohon dikemas dengan aman",
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "store": {
      "id": 1,
      "name": "Tech Store",
      "address": "Jl. Merdeka No. 10"
    },
    "items": [
      {
        "id": 1,
        "order_id": 1,
        "product_id": 1,
        "variant_id": 2,
        "product_name": "Laptop Asus",
        "variant_name": "RAM 8GB",
        "quantity": 2,
        "unit_price": 15000000,
        "total_price": 30000000
      },
      {
        "id": 2,
        "order_id": 1,
        "product_id": 3,
        "variant_id": null,
        "product_name": "Mouse Gaming",
        "variant_name": null,
        "quantity": 1,
        "unit_price": 12000000,
        "total_price": 12000000
      }
    ],
    "status_history": [
      {
        "id": 1,
        "order_id": 1,
        "status": "pending",
        "notes": "Order created",
        "created_by": 1,
        "created_at": "2024-01-15T10:30:00Z"
      }
    ]
  }
}
```

Response Body Error:

```json
{
  "errors": "Order not found or unauthorized"
}
```

---

## Get Store Orders (Store Owner)

Endpoint: `GET /api/stores/:storeId/orders`

Headers:

- Authorization: Bearer <token>

Query Params:

- page: Page number, default 1 (optional)
- size: Items per page, default 10 (optional)
- payment: Filter by payment status (optional)

Response Body Success:

```json
{
  "meta": {
    "page": 1,
    "size": 10,
    "total": 50,
    "total_pages": 5
  },
  "data": [
    {
      "id": 1,
      "user_id": 1,
      "order_number": "ORD-20240115-001",
      "subtotal": 42000000,
      "discount_amount": 500000,
      "total_amount": 41500000,
      "payment": 41500000,
      "notes": "Mohon dikemas dengan aman",
      "items_count": 2,
      "created_at": "2024-01-15T10:30:00Z",
      "customer": {
        "id": 1,
        "name": "Adi Salafudin",
        "email": "adi@example.com"
      }
    }
  ]
}
```

Response Body Error:

```json
{
  "errors": "Store not found or unauthorized"
}
```

---

## Update Order Payment

Endpoint: `PATCH /api/orders/:orderId/payment`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "payment": 41500000,
  "notes": "Payment received via bank transfer"
}
```

Response Body Success:

```json
{
  "message": "Order payment updated successfully",
  "data": {
    "id": 1,
    "order_number": "ORD-20240115-001",
    "payment": 41500000,
    "updated_at": "2024-01-15T11:00:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "Order not found or unauthorized"
}
```

---

## Update Order Notes

Endpoint: `PATCH /api/orders/:orderId/notes`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "notes": "Mohon dikemas dengan bubble wrap"
}
```

Response Body Success:

```json
{
  "message": "Order notes updated successfully",
  "data": {
    "id": 1,
    "order_number": "ORD-20240115-001",
    "notes": "Mohon dikemas dengan bubble wrap",
    "updated_at": "2024-01-15T11:30:00Z"
  }
}
```

---

## Add Order Status History

Endpoint: `POST /api/orders/:orderId/status-history`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "status": "processing",
  "notes": "Order sedang diproses"
}
```

Response Body Success:

```json
{
  "message": "Order status added successfully",
  "data": {
    "id": 2,
    "order_id": 1,
    "status": "processing",
    "notes": "Order sedang diproses",
    "created_by": 2,
    "created_at": "2024-01-15T12:00:00Z"
  }
}
```

---

## Get Order Status History

Endpoint: `GET /api/orders/:orderId/status-history`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "data": [
    {
      "id": 1,
      "order_id": 1,
      "status": "pending",
      "notes": "Order created",
      "created_by": 1,
      "created_at": "2024-01-15T10:30:00Z",
      "user": {
        "id": 1,
        "name": "Customer"
      }
    },
    {
      "id": 2,
      "order_id": 1,
      "status": "processing",
      "notes": "Order sedang diproses",
      "created_by": 2,
      "created_at": "2024-01-15T12:00:00Z",
      "user": {
        "id": 2,
        "name": "Store Owner"
      }
    }
  ]
}
```

---

## Cancel Order (Soft Delete)

Endpoint: `DELETE /api/orders/:orderId`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "reason": "Customer cancelled order"
}
```

Response Body Success:

```json
{
  "message": "Order cancelled successfully"
}
```

Response Body Error:

```json
{
  "errors": "Order cannot be cancelled or not found"
}
```

---

## Get Order Statistics (Store Owner)

Endpoint: `GET /api/stores/:storeId/orders/statistics`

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
    "total_orders": 45,
    "total_revenue": 125000000,
    "paid_orders": 40,
    "unpaid_orders": 5,
    "average_order_value": 2777777,
    "total_items_sold": 128,
    "top_products": [
      {
        "product_id": 1,
        "product_name": "Laptop Asus",
        "quantity_sold": 15,
        "revenue": 45000000
      }
    ]
  }
}
```

---

## Bulk Update Payment Status

Endpoint: `PATCH /api/stores/:storeId/orders/bulk-payment`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "order_ids": [1, 2, 3],
  "payment_amounts": [41500000, 25000000, 18000000],
  "notes": "Batch payment processing"
}
```

Response Body Success:

```json
{
  "message": "3 orders payment updated successfully",
  "data": {
    "updated_count": 3,
    "failed_count": 0,
    "total_payment": 84500000
  }
}
```

---

## Get Unpaid Orders Summary

Endpoint: `GET /api/stores/:storeId/orders/unpaid`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "data": {
    "total_unpaid_orders": 12,
    "total_unpaid_amount": 156000000,
    "orders": [
      {
        "id": 1,
        "order_number": "ORD-20240115-001",
        "customer_name": "Adi Salafudin",
        "total_amount": 41500000,
        "days_overdue": 3,
        "created_at": "2024-01-15T10:30:00Z"
      }
    ]
  }
}
```
