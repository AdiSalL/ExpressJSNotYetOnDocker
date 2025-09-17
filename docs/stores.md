# Stores API Spec

# Create store API

Endpoint: POST /api/stores
Headers:
-Authorization: token
Request Body :

```json
{
  "name": "Toko Adi",
  "address": "Jl. Merdeka No. 10",
  "email": "tokoadi@gmail.com",
  "no_hp": 0810101010
}
```

Response Body Success :

```json
{
  "data": {
    "id": 1,
    "name": "Toko Adi",
    "address": "Jl. Merdeka No. 10",
    "email": "tokoadi@gmail.com",
    "user_id": 1
  }
}
```

Response Body Error :

```json
{
  "errors": "Email already registered for store"
}
```

# Get All Stores

Endpoint: GET /api/stores

Response Body Success :

```json
{
  "data": [
    {
      "id": 1,
      "name": "Toko Adi",
      "address": "Jl. Merdeka No. 10",
      "email": "tokoadi@gmail.com",
      "user_id": 1
    },
    {
      "id": 2,
      "name": "Toko Budi",
      "address": "Jl. Sudirman No. 5",
      "email": "tokobudi@gmail.com",
      "user_id": 2
    }
  ]
}
```

# Get Store by ID

Endpoint: GET /api/stores/:id
Headers:
-Authorization: token

Response Body Success :

```json
{
  "data": {
    "id": 1,
    "name": "Toko Adi",
    "address": "Jl. Merdeka No. 10",
    "email": "tokoadi@gmail.com",
    "user_id": 1
  }
}
```

Response Body Error :

```json
{
  "errors": "Store not found"
}
```

# Update Store

Endpoint: PUT /api/stores/:id
Headers:
-Authorization: token
Request Body :

```json
{
  "name": "Toko Adi Update",
  "address": "Jl. Merdeka No. 20",
  "email": "tokoadi_update@gmail.com"
}
```

Response Body Success :

```json
{
  "data": {
    "id": 1,
    "name": "Toko Adi Update",
    "address": "Jl. Merdeka No. 20",
    "email": "tokoadi_update@gmail.com",
    "user_id": 1
  }
}
```

Response Body Error :

```json
{
  "errors": "Nothing changed"
}
```

# Delete Store

Endpoint: DELETE /api/stores/:id
Headers:
-Authorization: token

Response Body Success :

```json
{
  "message": "Store deleted successfully"
}
```

Response Body Error :

```json
{
  "errors": "Store not found or unauthorized"
}
```
