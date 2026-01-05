# FCM Token APIs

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