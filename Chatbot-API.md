# Chatbot

## POST /api/chatbot

Ask question and get response from Google Gemini.
The response will based on the user's information in database.

### Request Example

```bash
curl -X GET "https://api.example.com/api/chatbot/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
  -d '{
    "message": "Please recommend some physcial activities for me."
  }'
```

### Response Example

```json
{$response_message}
```

### Status Codes

- 200: Success
- 400: User not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to ask question to AI
