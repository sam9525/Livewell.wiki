# All tracking data

## GET /api/tracking

Get user's tracking data for a week, default to current week.
Range can be change using two variables start_date and end_date on the url.

### Request Example

```bash
curl -X GET "https://api.example.com/api/tracking/(email or google)?start_date=$startOfWeek&end_date=$endOfWeek \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
```

### Response Example

```json
[
  {
    "id": $user_id,
    "current_steps": 500,
    "current_water_intake_ml": 1500,
    "target_steps": 6000,
    "target_water_intake_ml": 2000,
    "date": "2026-01-05"
  },
  {
    "id": $user_id,
    "current_steps": 2000,
    "current_water_intake_ml": 1000,
    "target_steps": 6000,
    "target_water_intake_ml": 2000,
    "date": "2026-01-06"
  }
  ...
]
```

### Status Codes
- 200: Success
- 400: User tracking data not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to get user's tracking data

# Today tracking data

## GET /api/tracking/today

Get user's tracking data for the current day.

### Request Example

```bash
curl -X GET "https://api.example.com/api/tracking/today/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
```

### Response Example

```json
[
  {
    "id": $user_id,
    "current_steps": 500,
    "current_water_intake_ml": 1500,
    "target_steps": 6000,
    "target_water_intake_ml": 2000,
    "date": $current_date
  }
]
```

### Status Codes
- 200: Success
- 400: User today's tracking data not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to get user's tracking data for current day

## PUT /api/tracking/today

Update user's current tracking data.

### Request Example

```bash
curl -X PUT "https://api.example.com/api/tracking/today/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
  -d '{
    "current_steps": $current_steps,
    "current_water_intake_ml": $current_water_intake_ml,
  }'
```

### Response Example

```json
{"Current tracking data updated successfully"}
```

### Status Codes
- 200: Success
- 400: User today's tracking data not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to update user's current tracking data

## PUT /api/tracking/today/targets

Update user's target tracking data.

### Request Example

```bash
curl -X PUT "https://api.example.com/api/tracking/today/targets/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
  -d '{
    "target_steps": $target_steps,
    "target_water_intake_ml": $target_water_intake_ml,
  }'
```

### Response Example

```json
{"Target tracking data updated successfully"}
```

### Status Codes
- 200: Success
- 400: User today's tracking data not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to update user's target tracking data
