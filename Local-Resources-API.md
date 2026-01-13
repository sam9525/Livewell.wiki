# Local Resources

## GET /api/local-resources

Get local resources based on user's postcode in the database.

### Request Example

```bash
curl -X GET "https://api.example.com/api/local-resources/(email or google)?postcode={$postcode}" \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json"
```

### Response Example

```json
{
  [
    {
      "id": "id",
      "name": "name",
      "category": "activity",
      "description": "description",
      "address": "address",
      "postcode": "5000",
      "contact_info": "contactInfo"
    }
  ],
  ...
}
```

### Status Codes

- 200: Success
- 401: Invalid JWT token
- 500: Failed to get local resources list
