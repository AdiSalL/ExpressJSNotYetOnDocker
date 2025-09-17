# Categories API Spec

## Create Category

Endpoint: POST /api/stores/:storeId/categories
Headers:

- Authorization: Bearer <token>
  Request Body :

```json
{
  "name": "Elektronik"
}
```

Response Body Success :

```json
{
  "messages": "Category created successfully",
  "data": {
    "id": 1,
    "name": "Elektronik",
    "store_id": 1
  }
}
```

Response Body Error :

```json
{
  "errors": "Category Already Exist!"
}
```

## Get All Categories of a Store

Endpoint: GET /api/stores/:storeId/categories

Response Body Success :

```json
{
  "data": [
    {
      "id": 1,
      "name": "Elektronik",
      "store_id": 1
    },
    {
      "id": 2,
      "name": "Fashion",
      "store_id": 1
    }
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

## Update Category

Endpoint: PUT /api/stores/:storeId/categories/:categoryId
Request Body :

```json
{
  "name": "Elektronik & Gadget"
}
```

Response Body Success :

```json
{
  "messages": "Category updated successfully",
  "data": {
    "id": 1,
    "name": "Elektronik & Gadget",
    "store_id": 1
  }
}
```

Response Body Error :

```json
{
  "errors": "Category not found or unauthorized"
}
```

## Delete Category

Endpoint: DELETE /api/stores/:storeId/categories/:categoryId
Headers:

- Authorization: Bearer <token>
  Request Body :

Response Body Success :

```json
{
  "messages": "Category deleted successfully",
  "data": "OK"
}
```

Response Body Error :

```json
{
  "errors": "Products not found or unauthorized"
}
```
