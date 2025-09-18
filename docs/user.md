# User API Spec

# Register use API

Endpoint: POST /api/users
Request Body :

```json
{
  "email": "adiefsal@gmail.com",
  "password": "rahasia",
  "name": "Adi Salafudin"
}
```

Response Body Success :

```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "Adi Salafudin",
    "email": "adiefsal@gmail.com",
    "created_at": "date",
    "updated_at": "null"
  }
}
```

Response Body Error :

```json
{
  "success": false,
  "errors": "Email already registered"
}
```

# Login API Users

Endpoint: POST /api/users/login
Request Body :

```json
{
  "email": "adiefsal@gmail.com",
  "password": "rahasia"
}
```

Response Body Success :

```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "Adi Salafudin",
    "email": "adiefsal@gmail.com",
    "token": "jwt_token_here"
  }
}
```

Response Body Error :

```json
{
  "success": false,
  "errors": "Email or password is wrong"
}
```

# Update API Users

Endpoint: PUT /api/users/:id
Headers:
-Authorization: token
Request Body :

```json
{
  "name": "adisalafudin",
  "email": "adiefsal@gmail.com",
  "password": "rahasia"
}
```

Response Body Success :

```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "Adi Salafudin",
    "email": "adiefsal@gmail.com",
    "created_at": "date",
    "updated_at": "date"
  }
}
```

Response Body Error :

```json
{
  "success": false,
  "errors": "Nothing changed"
}
```

# Logout API Users

Endpoint: DELETE /api/users/logout
Headers:
-Authorization: token

Response Body Success :

```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

Response Body Error :

```json
{
  "success": false,
  "errors": "Unauthorized"
}
```
