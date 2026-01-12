# Goal Recommendation

## GET /api/goal/recommendation

Get user's all goal recommendations.

### Request Example

```bash
curl -X GET "https://api.example.com/api/goal/recommendation/(email or google)" \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json"
```

### Response Example

```json
[
  {
    "id": "recommendation_uuid",
    "user_id": "user_uuid",
    "title": "Your Weekly Health Goals",
    "type": "goal_recommendation",
    "steps_target": "8000",
    "water_intake_ml_target": "2000",
    "description": "Increase your daily steps.",
    "created_at": "2026-01-12T...",
    "already_set": false
  }
]
```

### Status Codes

- 200: Success
- 401: Invalid JWT token
- 500: Failed to get user's goal recommendation list

## PUT /api/goal/recommendation

Update a specific goal recommendation.

### Request Example

```bash
curl -X PUT "https://api.example.com/api/goal/recommendation/(email or google)/$recommend_id" \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
  -d '{
    "already_set": true
  }'
```

### Response Example

```json
{"Goal recommendation updated successfully"}
```

### Status Codes

- 200: Success
- 401: Invalid JWT token
- 500: Failed to update goal recommendation
