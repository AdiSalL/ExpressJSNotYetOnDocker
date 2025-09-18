# User Address API Specification

## Overview

This API provides endpoints for managing user addresses including creating, reading, updating, deleting, and setting primary addresses.

**Base URL:** `/api`

## Authentication

All endpoints require authentication via Bearer token in the Authorization header:

```
Authorization: Bearer {token}
```

## Data Models

### Address Object

```json
{
  "id": 1,
  "user_id": 1,
  "label": "Rumah",
  "recipient_name": "Adi Salafudin",
  "phone": "08123456789",
  "address": "Jl. Contoh No. 123",
  "city": "Jakarta",
  "postal_code": "12345",
  "is_primary": true,
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

## Endpoints

### Get User Addresses

Retrieves all addresses for the authenticated user.

**Endpoint:** `GET /api/user-addresses`

**Headers:**

- `Authorization: Bearer {token}` (required)

**Query Parameters:**

- `limit` (optional): Maximum number of results (default: 50)
- `offset` (optional): Number of results to skip (default: 0)

**Response:**

**Success (200 OK):**

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "user_id": 1,
      "label": "Rumah",
      "recipient_name": "Adi Salafudin",
      "phone": "08123456789",
      "address": "Jl. Contoh No. 123",
      "city": "Jakarta",
      "postal_code": "12345",
      "is_primary": true,
      "created_at": "2024-01-15T10:30:00Z",
      "updated_at": "2024-01-15T10:30:00Z"
    }
  ]
}
```

**Error (401 Unauthorized):**

```json
{
  "success": false,
  "errors": "Unauthorized"
}
```

---

### Create User Address

Creates a new address for the authenticated user.

**Endpoint:** `POST /api/user-addresses`

**Headers:**

- `Authorization: Bearer {token}` (required)
- `Content-Type: application/json`

**Request Body:**

```json
{
  "label": "Kantor",
  "recipient_name": "Adi Salafudin",
  "phone": "08123456789",
  "address": "Jl. Kantor No. 456",
  "city": "Jakarta",
  "postal_code": "54321"
}
```

**Request Body Parameters:**

- `label` (string, required): Address label (e.g., "Rumah", "Kantor")
- `recipient_name` (string, required): Name of the recipient
- `phone` (string, required): Phone number
- `address` (string, required): Full address
- `city` (string, required): City name
- `postal_code` (string, required): Postal/ZIP code

**Response:**

**Success (201 Created):**

```json
{
  "success": true,
  "data": {
    "id": 2,
    "user_id": 1,
    "label": "Kantor",
    "recipient_name": "Adi Salafudin",
    "phone": "08123456789",
    "address": "Jl. Kantor No. 456",
    "city": "Jakarta",
    "postal_code": "54321",
    "is_primary": false,
    "created_at": "2024-01-15T11:00:00Z",
    "updated_at": "2024-01-15T11:00:00Z"
  }
}
```

**Error (400 Bad Request):**

```json
{
  "success": false,
  "errors": {
    "label": ["Label is required"],
    "recipient_name": ["Recipient name is required"],
    "phone": ["Phone number is required"],
    "address": ["Address is required"],
    "city": ["City is required"],
    "postal_code": ["Postal code is required"]
  }
}
```

**Error (401 Unauthorized):**

```json
{
  "success": false,
  "errors": "Unauthorized"
}
```

---

### Update User Address

Updates an existing address for the authenticated user.

**Endpoint:** `PUT /api/user-addresses/{id}`

**Headers:**

- `Authorization: Bearer {token}` (required)
- `Content-Type: application/json`

**Path Parameters:**

- `id` (integer, required): Address ID

**Request Body:**

```json
{
  "label": "Rumah Baru",
  "recipient_name": "Adi Salafudin Updated",
  "phone": "08987654321",
  "address": "Jl. Baru No. 789",
  "city": "Bandung",
  "postal_code": "67890"
}
```

**Response:**

**Success (200 OK):**

```json
{
  "success": true,
  "data": {
    "id": 1,
    "user_id": 1,
    "label": "Rumah Baru",
    "recipient_name": "Adi Salafudin Updated",
    "phone": "08987654321",
    "address": "Jl. Baru No. 789",
    "city": "Bandung",
    "postal_code": "67890",
    "is_primary": true,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T12:00:00Z"
  }
}
```

**Error (404 Not Found):**

```json
{
  "success": false,
  "errors": "Address not found"
}
```

**Error (401 Unauthorized):**

```json
{
  "success": false,
  "errors": "Unauthorized"
}
```

**Error (403 Forbidden):**

```json
{
  "success": false,
  "errors": "You don't have permission to update this address"
}
```

---

### Delete User Address

Deletes an existing address for the authenticated user.

**Endpoint:** `DELETE /api/user-addresses/{id}`

**Headers:**

- `Authorization: Bearer {token}` (required)

**Path Parameters:**

- `id` (integer, required): Address ID

**Response:**

**Success (200 OK):**

```json
{
  "success": true,
  "message": "Address deleted successfully"
}
```

**Error (404 Not Found):**

```json
{
  "success": false,
  "errors": "Address not found"
}
```

**Error (400 Bad Request):**

```json
{
  "success": false,
  "errors": "Cannot delete primary address. Please set another address as primary first."
}
```

**Error (401 Unauthorized):**

```json
{
  "success": false,
  "errors": "Unauthorized"
}
```

**Error (403 Forbidden):**

```json
{
  "success": false,
  "errors": "You don't have permission to delete this address"
}
```

---

### Set Primary Address

Sets an address as the primary address for the authenticated user.

**Endpoint:** `PATCH /api/user-addresses/{id}/set-primary`

**Headers:**

- `Authorization: Bearer {token}` (required)

**Path Parameters:**

- `id` (integer, required): Address ID to set as primary

**Response:**

**Success (200 OK):**

```json
{
  "success": true,
  "data": {
    "id": 2,
    "user_id": 1,
    "label": "Kantor",
    "recipient_name": "Adi Salafudin",
    "phone": "08123456789",
    "address": "Jl. Kantor No. 456",
    "city": "Jakarta",
    "postal_code": "54321",
    "is_primary": true,
    "created_at": "2024-01-15T11:00:00Z",
    "updated_at": "2024-01-15T13:00:00Z"
  }
}
```

**Error (404 Not Found):**

```json
{
  "success": false,
  "errors": "Address not found"
}
```

**Error (401 Unauthorized):**

```json
{
  "success": false,
  "errors": "Unauthorized"
}
```

**Error (403 Forbidden):**

```json
{
  "success": false,
  "errors": "You don't have permission to modify this address"
}
```

## Error Codes

| Status Code | Description                              |
| ----------- | ---------------------------------------- |
| 200         | Success                                  |
| 201         | Created                                  |
| 400         | Bad Request - Invalid input data         |
| 401         | Unauthorized - Invalid or missing token  |
| 403         | Forbidden - Insufficient permissions     |
| 404         | Not Found - Resource doesn't exist       |
| 422         | Unprocessable Entity - Validation errors |
| 500         | Internal Server Error                    |

## Notes

1. **Primary Address Logic**: Only one address can be primary per user. When setting a new primary address, the previous primary address will automatically be set to non-primary.

2. **Validation Rules**:

   - All required fields must be provided
   - Phone numbers should follow Indonesian format
   - Postal codes should be 5 digits
   - Labels should be descriptive (e.g., "Rumah", "Kantor", "Apartemen")

3. **Rate Limiting**: API calls are limited to 100 requests per minute per user.

4. **Data Persistence**: All timestamps are in ISO 8601 format (UTC).

5. **Security**: Users can only access and modify their own addresses.
