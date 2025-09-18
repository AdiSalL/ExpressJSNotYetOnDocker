# Cart Items API Spec

## Add Item to Cart

Endpoint: `POST /api/users/:userId/carts/items`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "product_id": 1,
  "variant_id": 2, // optional
  "quantity": 2
}
```

Response Body Success:

```json
{
  "message": "Item added to cart successfully",
  "data": {
    "id": 1,
    "cart_id": 1,
    "product_id": 1,
    "variant_id": 2,
    "quantity": 2,
    "price": 20000,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "Product not found or insufficient stock"
}
```

---

## Get User's Cart Items

Endpoint: `GET /api/users/:userId/carts/items`

Headers:

- Authorization: Bearer <token>

Query Params:

- search: Search by product name (optional)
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
  "data": {
    "cart_id": 1,
    "total_items": 5,
    "subtotal": 150000,
    "items": [
      {
        "id": 1,
        "cart_id": 1,
        "product_id": 1,
        "variant_id": 2,
        "quantity": 2,
        "price": 20000,
        "total_price": 40000,
        "created_at": "2024-01-15T10:30:00Z",
        "updated_at": "2024-01-15T10:30:00Z",
        "product": {
          "id": 1,
          "name": "Laptop Asus",
          "image": "laptop-asus.jpg",
          "store": {
            "id": 1,
            "name": "Tech Store"
          }
        },
        "variant": {
          "id": 2,
          "name": "RAM",
          "value": "8GB"
        }
      },
      {
        "id": 2,
        "cart_id": 1,
        "product_id": 3,
        "variant_id": null,
        "quantity": 1,
        "price": 110000,
        "total_price": 110000,
        "created_at": "2024-01-15T11:00:00Z",
        "updated_at": "2024-01-15T11:00:00Z",
        "product": {
          "id": 3,
          "name": "Mouse Gaming",
          "image": "mouse-gaming.jpg",
          "store": {
            "id": 1,
            "name": "Tech Store"
          }
        },
        "variant": null
      }
    ]
  }
}
```

Response Body Error:

```json
{
  "errors": "Unauthorized or cart not found"
}
```

---

## Get Single Cart Item

Endpoint: `GET /api/users/:userId/carts/items/:itemId`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "data": {
    "id": 1,
    "cart_id": 1,
    "product_id": 1,
    "variant_id": 2,
    "quantity": 2,
    "price": 20000,
    "total_price": 40000,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "product": {
      "id": 1,
      "name": "Laptop Asus",
      "image": "laptop-asus.jpg",
      "price": 15000000,
      "discount": 10,
      "stock": 5
    },
    "variant": {
      "id": 2,
      "name": "RAM",
      "value": "8GB",
      "stock": 3
    }
  }
}
```

Response Body Error:

```json
{
  "errors": "Cart item not found"
}
```

---

## Update Cart Item Quantity

Endpoint: `PUT /api/users/:userId/carts/items/:itemId`

Headers:

- Authorization: Bearer <token>

Request Body:

```json
{
  "quantity": 3
}
```

Response Body Success:

```json
{
  "message": "Cart item updated successfully",
  "data": {
    "id": 1,
    "cart_id": 1,
    "product_id": 1,
    "variant_id": 2,
    "quantity": 3,
    "price": 20000,
    "total_price": 60000,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T12:00:00Z"
  }
}
```

Response Body Error:

```json
{
  "errors": "Insufficient stock or cart item not found"
}
```

---

## Remove Item from Cart

Endpoint: `DELETE /api/users/:userId/carts/items/:itemId`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "message": "Item removed from cart successfully",
  "data": "OK"
}
```

Response Body Error:

```json
{
  "errors": "Cart item not found or unauthorized"
}
```

---

## Clear All Cart Items

Endpoint: `DELETE /api/users/:userId/carts/items`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "message": "Cart cleared successfully",
  "data": "OK"
}
```

Response Body Error:

```json
{
  "errors": "Unauthorized or cart not found"
}
```

---

## Get Cart Summary

Endpoint: `GET /api/users/:userId/carts/summary`

Headers:

- Authorization: Bearer <token>

Response Body Success:

```json
{
  "data": {
    "cart_id": 1,
    "total_items": 5,
    "total_quantity": 8,
    "subtotal": 150000,
    "estimated_shipping": 15000,
    "estimated_total": 165000,
    "stores": [
      {
        "store_id": 1,
        "store_name": "Tech Store",
        "items_count": 3,
        "subtotal": 100000
      },
      {
        "store_id": 2,
        "store_name": "Fashion Store",
        "items_count": 2,
        "subtotal": 50000
      }
    ]
  }
}
```

Response Body Error:

```json
{
  "errors": "Cart is empty or not found"
}
```
