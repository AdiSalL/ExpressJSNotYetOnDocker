# Products API Spec

## Create products API

Endpoint: POST /api/stores/:storeId/products
Headers:

- Authorization: Bearer <token>
  Request Body :

```json
{
  "name": "Laptop Asus",
  "harga": 15000000,
  "discount": 10
}
```

Response Body Success :

```json
{
  "messages": "Products created successfully",
  "data": {
    "id": 1,
    "name": "Laptop Asus",
    "harga": 15000000,
    "discount": 10,
    "store_id": 1
  }
}
```

Response Body Error :

```json
{
  "errors": "Store not found or unauthorized"
}
```

## Get all products API

Endpoint: GET /api/products

Response Body Success :

```json
{
  "data": [
    {
      "id": 1,
      "name": "Laptop Asus",
      "harga": 15000000,
      "discount": 10,
      "store_id": 1
    },
    {
      "id": 2,
      "name": "Laptop Asus",
      "harga": 15000000,
      "discount": 10,
      "store_id": 1
    }
  ]
}
```

## Get all products API (with search + pagination)

Endpoint: GET /api/products?search=laptop&page=1&size=10
Query Params:

- search: Search by name products
- page: number of page, default 1
- size : size per page, default 10
  Response Body Success :

```json
{
  "meta": {
    "page": 1,
    "size": 10,
    "total": 10,
    "total_pages": 3
  },
  "data": [
    {
      "id": 1,
      "name": "Laptop Asus",
      "harga": 15000000,
      "discount": 10,
      "store_id": 1
    },
    {
      "id": 2,
      "name": "Laptop Lenovo",
      "harga": 12000000,
      "discount": 5,
      "store_id": 1
    }
  ]
}
```

## Get all products on store API

Endpoint: GET /api/stores/:idStore/products

Response Body Success :

```json
{
  "data": [
    {
      "id": 1,
      "name": "Laptop Asus",
      "harga": 15000000,
      "discount": 10,
      "store_id": 1
    },
    {
      "id": 2,
      "name": "Laptop Asus",
      "harga": 15000000,
      "discount": 10,
      "store_id": 1
    }
  ]
}
```

## Get all products on store API (with pagination + search)

Endpoint: GET /api/stores/:idStore/products?search=<keyword>&page=<number>&size=<number>
Query Params:

- search: Search by name products
- page: number of page, default 1
- size : size per page, default 10
  Response Body Success :

```json
{
  "meta": {
    "page": 1,
    "size": 10,
    "total": 10,
    "total_pages": 3
  },
  "data": [
    {
      "id": 1,
      "name": "Laptop Asus",
      "harga": 15000000,
      "discount": 10,
      "store_id": 1
    },
    {
      "id": 2,
      "name": "Laptop Lenovo",
      "harga": 12000000,
      "discount": 5,
      "store_id": 1
    }
  ]
}
```

## Get one products on store API

Endpoint: GET /api/stores/:idStore/products/:idProducts

Response Body Success :

```json
{
  "data": {
    "id": 1,
    "name": "Laptop Asus",
    "harga": 15000000,
    "discount": 10,
    "store_id": 1
  }
}
```

## Update products API

Endpoint: PUT /api/stores/:storeId/products/:productId
Headers:

- Authorization: Bearer <token>
  Request Body :

```json
{
  "id": "id_product",
  "name": "Laptop Asus",
  "harga": 15000000,
  "discount": 10,
  "store_id": 1
}
```

Response Body Success :

```json
{
  "messages": "Products update successfully",
  "data": {
    "id": 1,
    "name": "Laptop Asus",
    "harga": 15000000,
    "discount": 10,
    "store_id": 1
  }
}
```

Response Body Error :

```json
{
  "errors": "Store not found or unauthorized"
}
```

## Delete products API

Endpoint: DELETE /api/stores/:storeId/products/:productId
Headers:

- Authorization: Bearer <token>

Response Body Success :

```json
{
  "messages": "Products deleted successfully",
  "data": "OK"
}
```

Response Body Error :

```json
{
  "errors": "Products not found or unauthorized"
}
```
