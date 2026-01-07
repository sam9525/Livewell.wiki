# Medications

## Model

```json
{
    "id": $med_id,
    "name":  String,
    "dose_value": Integer,
    "dose_unit": String,
    "frequency_type": String,
    "frequency_time": String,
    "start_date": Date,
    "durations": String,
    "notes": String,
    "created_at": Date,
    "updated_at": Date
}
```

## GET /api/health/medication

Get user's all medication list.

### Request Example

```bash
curl -X GET "https://api.example.com/api/health/medication/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
```

### Response Example

```json
{
  [
      {
          "id": $med_id,
          "name": "Aspirin",
          "dose_value": 10,
          "dose_unit": "mg",
          "frequency_type": "Daily",
          "frequency_time": "08:00",
          "start_date": "2026-01-01",
          "durations": "1 month",
          "notes": "Take 30 mins after meal",
          "created_at": "2026-01-01",
          "updated_at": "2026-01-01"
      }
  ],
  ...
}
```

### Status Codes

- 200: Success
- 400: User auth not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to get user's medication list

## POST /api/health/medication

Add new medication list.

### Request Example

```bash
curl -X POST "https://api.example.com/api/health/medication/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
  -d '{
      "name": "Aspirin",
      "dose_value": 10,
      "dose_unit": "mg",
      "frequency_type": "Daily",
      "frequency_time": "08:00",
      "start_date": "2026-01-01",
      "durations": "1 month",
      "notes": "Take 30 mins after meal"
  }'
```

### Response Example

```json
{"Medication added successfully"}
```

### Status Codes

- 200: Success
- 400: User auth not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to add new medication list

## GET /api/health/medication/$med_id

Get specific one of medication list.

### Request Example

```bash
curl -X GET "https://api.example.com/api/health/medication/$med_id/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
```

### Response Example

```json
{
    "id": $med_id,
    "name": "Aspirin",
    "dose_value": 10,
    "dose_unit": "mg",
    "frequency_type": "Daily",
    "frequency_time": "08:00",
    "start_date": "2026-01-01",
    "durations": "1 month",
    "notes": "Take 30 mins after meal",
    "created_at": "2026-01-01",
    "updated_at": "2026-01-01"
}
```

### Status Codes

- 200: Success
- 400: User auth not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to get specific medication list

## PUT /api/health/medication/$med_id

Update specific one of medication list.

### Request Example

```bash
curl -X PUT "https://api.example.com/api/health/medication/$med_id/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
  -d '{
      "name": "Aspirin",
      "dose_value": 10,
      "dose_unit": "mg",
      "frequency_type": "Daily",
      "frequency_time": "08:00",
      "start_date": "2026-01-01",
      "durations": "1 month",
      "notes": "Take 30 mins after meal"
  }' \
```

### Response Example

```json
{"Medication updated successfully"}
```

### Status Codes

- 200: Success
- 400: User auth not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to update specific medication list

## DELETE /api/health/medication/$med_id

Delete specific one of medication list.

### Request Example

```bash
curl -X DELETE "https://api.example.com/api/health/medication/$med_id/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
```

### Response Example

```json
{"Medication deleted successfully"}
```

### Status Codes

- 200: Success
- 400: User auth not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to delete specific medication list

# Vaccinations

## Model

```json
{
    "id": $vac_id,
    "name": String,
    "dose_date": Date,
    "next_dose_date": Date,
    "location": String,
    "notes": String,
    "created_at": Date,
    "updated_at": Date
}
```

## GET /api/health/vaccination

Get user's all vaccination list.

### Request Example

```bash
curl -X GET "https://api.example.com/api/health/vaccination/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
```

### Response Example

```json
{
  [
      {
          "id": $vac_id,
          "name": "Flu Shot",
          "dose_date": "2026-01-01",
          "next_dose_date": "2026-03-01",
          "location": "HCMC",
          "notes": "Drink more water",
          "created_at": "2026-01-01",
          "updated_at": "2026-01-01"
      }
  ],
  ...
}
```

### Status Codes

- 200: Success
- 400: User auth not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to get user's vaccination list

## POST /api/health/vaccination

Add new vaccination list.

### Request Example

```bash
curl -X POST "https://api.example.com/api/health/vaccination/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
  -d '{
      "name": "Flu Shot",
      "dose_date": "2026-01-01",
      "next_dose_date": "2026-03-01",
      "location": "HCMC",
      "notes": "Drink more water"
  }' \
```

### Response Example

```json
{"Vaccination added successfully"}
```

### Status Codes

- 200: Success
- 400: User auth not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to add new vaccination list

## GET /api/health/vaccination/$vac_id

Get specific one of vaccination list.

### Request Example

```bash
curl -X GET "https://api.example.com/api/health/vaccination/$vac_id/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
```

### Response Example

```json
{
    "id": $vac_id,
    "name": "Flu Shot",
    "dose_date": "2026-01-01",
    "next_dose_date": "2026-03-01",
    "location": "HCMC",
    "notes": "Drink more water",
    "created_at": "2026-01-01",
    "updated_at": "2026-01-01"
}
```

### Status Codes

- 200: Success
- 400: User auth not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to get specific vaccination list

## PUT /api/health/vaccination/$vac_id

Update specific one of vaccination list.

### Request Example

```bash
curl -X PUT "https://api.example.com/api/health/vaccination/$vac_id/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
  -d '{
      "name": "Flu Shot",
      "dose_date": "2026-01-01",
      "next_dose_date": "2026-03-01",
      "location": "HCMC",
      "notes": "Drink more water"
  }' \
```

### Response Example

```json
{"Vaccination updated successfully"}
```

### Status Codes

- 200: Success
- 400: User auth not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to update specific vaccination list

## DELETE /api/health/vaccination/$vac_id

Delete specific one of vaccination list.

### Request Example

```bash
curl -X DELETE "https://api.example.com/api/health/vaccination/$vac_id/(email or google) \
  -H "Authorization": "Bearer $jwtToken" \
  -H "Content-Type": "application/json" \
```

### Response Example

```json
{"Vaccination deleted successfully"}
```

### Status Codes

- 200: Success
- 400: User auth not found in Supabase
- 401: Invalid JWT token
- 404: Not found
- 500: Failed to delete specific vaccination list
