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

# Profile APIs

## POST /api/profile

Insert user's info into database (users_info table).

### Request Example

```bash
curl -X GET "https://api.example.com/api/profile/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
  -d '{
    "ageRange": "61 - 70",  
    "gender": "Female",  
    "exerciseFrequency": "2 - 3 times a week",  
    "exerciseTypes": ["Walking", "Yoga"],  
    "socialFrequency": "Once a week",  
    "mainGoals": ["Get fitter", "Improve mental wellbeing"],  
    "takesMedications": true,  
    "medicationDetails": "Aspirin daily, Vitamin D",
  }'
```

### Response Example
```json
{
  "statusCode" 200,
  "message": "User's info created successfully.",
}
```

### Status Codes
- 200: Success
- 400: User not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 409: User's info already exists
- 500: Failed to insert profile

## PUT /api/profile

Update user's profile.

### Request Example

```bash
curl -X GET "https://api.example.com/api/profile/(email or google) \
  -H "Content-Type": "application/json" \
  -H "Authorization": "Bearer $jwtToken" \
  -d '{
    "ageRange": "61 - 70",  
    "gender": "Female",  
    "exerciseFrequency": "2 - 3 times a week",  
    "exerciseTypes": ["Walking", "Yoga"],  
    "socialFrequency": "Once a week",  
    "mainGoals": ["Get fitter", "Improve mental wellbeing"],  
    "takesMedications": true,  
    "medicationDetails": "Aspirin daily, Vitamin D",
    "frailtyScore": 2.5,  
    "postcode": "5000",  
    "suburb": "Adelaide"  
  }'
```

### Response Example
```json
{
  "statusCode" 200,
  "message": "User's info updated successfully.",
}
```

### Status Codes
- 200: Success
- 400: User not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to insert user's profile

## GET /api/profile

Get user's profile.

### Request Example

```bash
curl -X GET "https://api.example.com/api/profile/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
```

### Response Example
```json
{
  "statusCode" 200,
  "message": "Profile updated successfully.",
  "ageRange": "61 - 70",  
  "gender": "Female",  
  "exerciseFrequency": "2 - 3 times a week",  
  "exerciseTypes": ["Walking", "Yoga"],  
  "socialFrequency": "Once a week",  
  "mainGoals": ["Get fitter", "Improve mental wellbeing"],  
  "takesMedications": true,  
  "medicationDetails": "Aspirin daily, Vitamin D",
  "frailtyScore": 2.5,  
  "postcode": "5000",  
  "suburb": "Adelaide"   
}
```

### Status Codes
- 200: Success
- 400: User not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to get user's profile

# FCM token APIs

## POST /api/fcm-noti/register-device

Register user's device token, check and insert to fcm_tokens table in DB.

### Request Example

```bash
curl -X GET "https://api.example.com/api/fcm-noti/register-device/(email or google) \
  -H "Content-Type": "application/json" \
  -H "Authorization": "Bearer $jwtToken" \
  -d '{
    "device_token": $jwtToken,
    "platform": "mobile",
  }'
```

### Response Example
```json
{
  "Device token registered successfully"  
}
```

### Status Codes
- 200: Success
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to register device token

## POST /api/fcm-noti/register-device

Unregister user's device token, delete token from fcm_tokens table in DB.

### Request Example

```bash
curl -X GET "https://api.example.com/api/fcm-noti/unregister-device/(email or google) \
  -H "Content-Type": "application/json" \
  -H "Authorization": "Bearer $jwtToken" \
```

### Response Example
```json
{
  "Device token unregistered successfully"  
}
```

### Status Codes
- 200: Success
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to delete device token