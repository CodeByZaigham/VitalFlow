# API Reference - Blood Donation System

Base URL: `http://localhost:8000/api`

## Authentication

All authenticated endpoints require the `Authorization` header:
```
Authorization: Bearer <jwt_token>
```

### Register
```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "name": "John Doe"
}

Response: 201 Created
{
  "id": "user-123",
  "email": "user@example.com",
  "name": "John Doe",
  "role": "customer",
  "created_at": "2024-12-25T10:00:00Z"
}
```

### Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}

Response: 200 OK
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "token_type": "bearer",
  "user": {
    "id": "user-123",
    "email": "user@example.com",
    "name": "John Doe",
    "role": "customer"
  }
}
```

### Get Current User
```http
GET /auth/me
Authorization: Bearer <token>

Response: 200 OK
{
  "id": "user-123",
  "email": "user@example.com",
  "name": "John Doe",
  "role": "customer",
  "created_at": "2024-12-25T10:00:00Z"
}
```

## Users (Admin Only)

### Get All Users
```http
GET /users
Authorization: Bearer <admin_token>

Response: 200 OK
[
  {
    "id": "user-123",
    "email": "user@example.com",
    "name": "John Doe",
    "role": "customer",
    "created_at": "2024-12-25T10:00:00Z"
  }
]
```

### Delete User
```http
DELETE /users/{user_id}
Authorization: Bearer <admin_token>

Response: 204 No Content
```

## Donors

### Get All Donors
```http
GET /donors?city=New York&blood_type=A+&is_available=true
Authorization: Bearer <token>

Response: 200 OK
[
  {
    "id": "donor-123",
    "user_id": "user-123",
    "name": "John Smith",
    "age": 28,
    "blood_type": "A+",
    "gender": "Male",
    "health_status": "Fit",
    "city": "New York",
    "phone": "+1-555-0101",
    "last_donation_date": "2024-09-15",
    "is_available": true,
    "created_at": "2024-12-25T10:00:00Z"
  }
]
```

### Create Donor
```http
POST /donors
Authorization: Bearer <token>
Content-Type: application/json

{
  "user_id": "user-123",
  "name": "John Smith",
  "age": 28,
  "blood_type": "A+",
  "gender": "Male",
  "health_status": "Fit",
  "city": "New York",
  "phone": "+1-555-0101",
  "last_donation_date": "2024-09-15",
  "is_available": true
}

Response: 201 Created
{
  "id": "donor-123",
  ...donor_data
}
```

### Delete Donor
```http
DELETE /donors/{donor_id}
Authorization: Bearer <admin_token>

Response: 204 No Content
```

## Blood Requests

### Get All Requests
```http
GET /requests?status=Pending&blood_type=A+
Authorization: Bearer <token>

Response: 200 OK
[
  {
    "id": "req-123",
    "user_id": "user-123",
    "user_name": "Alice Cooper",
    "blood_type": "A+",
    "quantity": 500,
    "city": "New York",
    "urgency": "High",
    "reason": "Emergency surgery",
    "status": "Pending",
    "created_at": "2024-12-25T10:00:00Z",
    "updated_at": "2024-12-25T10:00:00Z"
  }
]
```

### Get User's Requests
```http
GET /requests/user/{user_id}
Authorization: Bearer <token>

Response: 200 OK
[...user's requests]
```

### Create Request
```http
POST /requests
Authorization: Bearer <token>
Content-Type: application/json

{
  "user_id": "user-123",
  "user_name": "Alice Cooper",
  "blood_type": "A+",
  "quantity": 500,
  "city": "New York",
  "urgency": "High",
  "reason": "Emergency surgery"
}

Response: 201 Created
{
  "id": "req-123",
  "status": "Pending",
  ...request_data
}
```

### Update Request Status
```http
PUT /requests/{request_id}/status
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "status": "Approved"
}

Response: 200 OK
{
  "success": true,
  "message": "Request approved successfully"
}

Error Response (Insufficient Stock):
{
  "success": false,
  "message": "Insufficient blood stock"
}
```

## Donations

### Get All Donations
```http
GET /donations?blood_type=A+&date_from=2024-01-01&date_to=2024-12-31
Authorization: Bearer <admin_token>

Response: 200 OK
[
  {
    "id": "donation-123",
    "donor_id": "donor-123",
    "donor_name": "John Smith",
    "blood_type": "A+",
    "quantity": 450,
    "donation_date": "2024-12-15",
    "created_at": "2024-12-15T09:00:00Z"
  }
]
```

### Record Donation
```http
POST /donations
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "donor_id": "donor-123",
  "donor_name": "John Smith",
  "blood_type": "A+",
  "quantity": 450,
  "donation_date": "2024-12-25"
}

Response: 201 Created
{
  "id": "donation-123",
  ...donation_data
}

Note: This will automatically:
- Update blood inventory
- Update donor's last_donation_date
```

### Get Donation Stats
```http
GET /donations/stats
Authorization: Bearer <admin_token>

Response: 200 OK
{
  "total_donations": 150,
  "total_quantity": 67500,
  "by_blood_type": {
    "A+": 5000,
    "O-": 3500,
    ...
  }
}
```

## Blood Inventory

### Get All Inventory
```http
GET /inventory
Authorization: Bearer <token>

Response: 200 OK
[
  {
    "id": 1,
    "blood_type": "A+",
    "quantity": 5000,
    "last_updated": "2024-12-25T10:00:00Z"
  },
  {
    "id": 2,
    "blood_type": "A-",
    "quantity": 3000,
    "last_updated": "2024-12-25T10:00:00Z"
  },
  ...
]
```

### Get Inventory by Blood Type
```http
GET /inventory/A+
Authorization: Bearer <token>

Response: 200 OK
{
  "id": 1,
  "blood_type": "A+",
  "quantity": 5000,
  "last_updated": "2024-12-25T10:00:00Z"
}
```

### Update Inventory (Manual)
```http
PUT /inventory/A+
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "quantity": 5500
}

Response: 200 OK
{
  "id": 1,
  "blood_type": "A+",
  "quantity": 5500,
  "last_updated": "2024-12-25T10:30:00Z"
}
```

## Error Responses

### 400 Bad Request
```json
{
  "detail": "Validation error message"
}
```

### 401 Unauthorized
```json
{
  "detail": "Not authenticated"
}
```

### 403 Forbidden
```json
{
  "detail": "Not enough permissions"
}
```

### 404 Not Found
```json
{
  "detail": "Resource not found"
}
```

### 422 Unprocessable Entity
```json
{
  "detail": [
    {
      "loc": ["body", "field_name"],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```

## Query Parameters

### Filtering
Most list endpoints support filtering:
- `status` - Filter by status (Pending, Approved, Rejected)
- `blood_type` - Filter by blood type (A+, A-, B+, etc.)
- `city` - Filter by city name
- `is_available` - Filter available donors (true/false)
- `date_from` - Filter donations from date (YYYY-MM-DD)
- `date_to` - Filter donations to date (YYYY-MM-DD)

### Example
```http
GET /donors?city=New York&blood_type=A+&is_available=true
GET /donations?date_from=2024-01-01&date_to=2024-12-31
GET /requests?status=Pending&blood_type=O-
```

## Business Logic

### Blood Request Approval
When approving a request:
1. Check if requested quantity ≤ available quantity
2. If insufficient, return error
3. If sufficient, update request status to "Approved"
4. Decrease inventory by requested quantity
5. Update inventory's last_updated timestamp

### Recording Donation
When recording a donation:
1. Validate donor exists and is available
2. Check donor's health_status = "Fit"
3. Check last_donation_date is at least 3 months ago
4. If valid, create donation record
5. Increase inventory by donated quantity
6. Update donor's last_donation_date
7. Update inventory's last_updated timestamp

### Donor Registration
When registering as donor:
1. Age must be ≥ 18
2. health_status must be "Fit"
3. If last_donation_date provided, must be ≥ 3 months ago
4. Create donor record

## Rate Limiting

Consider implementing rate limiting on your FastAPI backend:
- Auth endpoints: 5 requests per minute
- Regular endpoints: 60 requests per minute
- Admin endpoints: 100 requests per minute

## CORS Configuration

Ensure your FastAPI backend allows requests from your frontend origin:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],  # Your frontend URL
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```
