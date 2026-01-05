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
