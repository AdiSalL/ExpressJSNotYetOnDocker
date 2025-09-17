# Categories API Spec

## Assign Product to Categories

Endpoint: POST /api/stores/:storeId/products/:productId/categories
Headers:

- Authorization: Bearer <token>
  Request Body :

```json
{
  "category_ids": [1, 2, 3]
}
```

Response Body Success :

```json
{
  "messages": "Product assigned to categories successfully",
  "data": {
    "categories": [
      { "id": 1, "name": "Elektronik" },
      { "id": 2, "name": "Laptop" },
      { "id": 3, "name": "Gaming" }
    ]
  }
}
```

## Get Categories of a Product

Endpoint: GET /api/stores/:storeId/products/:productId/categories

Response Body Success :

```json
{
  "data": [
    { "id": 1, "name": "Elektronik" },
    { "id": 3, "name": "Gaming" }
  ]
}
```

## Get All Categories of a Store

Endpoint: GET /api/stores/:storeId/categories/:idCategory

Response Body Success :

```json
{
  "data": {
    "id": 1,
    "name": "Elektronik",
    "store_id": 1
  }
}
```

## Remove Category

Endpoint: DELETE /api/stores/:storeId/products/:productId/categories/:categoryId
Headers:

- Authorization: Bearer <token>
  Request Body :

Response Body Success :

```json
{
  "messages": "Product removed from category successfully",
  "data": "OK"
}
```
