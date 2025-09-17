# Products Variants API Spec

## Create variants products API

Endpoint: POST /api/stores/:storeId/products/:productId/variants
Headers:

- Authorization: Bearer <token>
  Request Body :

```json
{
  "name": "16GB RAM",
  "harga": 17000000
}
```

Response Body Success :

```json
{
  "messages": "Variant created successfully",
  "data": {
    "id": 1,
    "name": "16GB RAM",
    "harga": 17000000,
    "product_id": 1
  }
}
```

Response Body Error :

```json
{
  "errors": "Unauthorized"
}
```

## Get all variants products API

Endpoint: GET /api/products

Response Body Success :

```json
{
  "data": [
    {
      "id": 1,
      "name": "8GB RAM",
      "harga": 15000000
    },
    {
      "id": 2,
      "name": "16GB RAM",
      "harga": 17000000
    }
  ]
}
```

## Get single variants products API

Endpoint: GET /api/stores/:storeId/products/:productId/variants/:variantId

Response Body Success :

```json
{
  "data": {
    "id": 2,
    "name": "16GB RAM",
    "harga": 17000000,
    "product_id": 1
  }
}
```

Response Body Error :

```json
{
  "errors": "Variants not found or unauthorized"
}
```

## Update variants products API

Endpoint: PUT /api/stores/:storeId/products/:productId/variants/:variantId
Headers:

- Authorization: Bearer <token>
  Request Body :

```json
{
  "name": "32GB RAM",
  "harga": 20000000
}
```

Response Body Success :

```json
{
  "messages": "Variant updated successfully",
  "data": {
    "id": 2,
    "name": "32GB RAM",
    "harga": 20000000,
    "product_id": 1
  }
}
```

Response Body Error :

```json
{
  "errors": "Products not found or unauthorized"
}
```

## Delete variants products API

Endpoint: DELETE /api/stores/:storeId/products/:productId/variants/:variantId
Headers:

- Authorization: Bearer <token>
  Request Body :

Response Body Success :

```json
{
  "messages": "Variant deleted successfully",
  "data": "OK"
}
```

Response Body Error :

```json
{
  "errors": "Products not found or unauthorized"
}
```
