> ![NOTE]
> fastAPI will control success status code 200.

## GET /health

### Request Example
```bash
curl -X GET "https://api.example.com/health
```

### Response Example
```json
{
  "statusCode": 200, 
  "message": "Backend is running"
}
```

### Status Codes
- 200: Success
- 404: Not found

# Authentication

## POST /api/auth/google

Authenticate Google ID token, create user in Aupabase auth and profiles table.

### Request Example
```bash
curl -X GET "https://api.example.com/api/google/auth \
  -H "Content-Type": "application/json" \
  -d '{
    "token": Google ID token,
  }'
```

### Response Example
```json
{
  "statusCode" 200,
  "token": JWT token,
}
```

### Status Codes
- 200: Success
- 400: User not found in Firebase
- 401: Invalid Google ID token
- 404: Not found
- 500: Authentication error / Failed to create auth user

* # [Profile APIs](Profile-APIs)

* # [FCM Token APIs](FCM-Token-APIs)

* # [Tracking data APIs](Tracking-data-APIs)

* # [Health APIs](Health-APIs)

* # [Chatbot API](Chatbot-API)

* # [Goal Recommendation APIs](Goal-Recommendation-APIs)

* # [Local Resources API](Local-Resources-API)