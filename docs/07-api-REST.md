# Diseño API REST - ProbarRuflo Última Milla Local

## 7.1 Principios de Diseño API

| Principio | Aplicación |
|--|--|
| **Simplicidad** | Endpoints mínimos viables |
| **Consistencia** | Nomenclatura uniforme |
| **Seguridad** | Auth en todos los endpoints |
| **Error Handling** | Mensajes claros |
| **Idempotencia** | PUT/POST idempotentes |

## 7.2 Endpoints Auth

### 7.2.1 Registro (Sign Up)

```typescript
POST /api/auth/signup

Request:
{
  "name": "Juan Pérez",
  "email": "juan@example.com",
  "password": "SuperSecret123",
  "phone": "+521234567890",
  "photoUrl": null  // Opcional
}

Response 201 Created:
{
  "userId": "uuid",
  "authUserId": "uuid",
  "session": {
    "access_token": "jwt_token",
    "refresh_token": "refresh_token",
    "expires_in": 15552000
  }
}

Error Responses:
400 Bad Request: { "error": "Email already exists" }
400 Bad Request: { "error": "Password too short" }
500 Internal Server Error: { "error": "Database error" }
```

### 7.2.2 Login

```typescript
POST /api/auth/login

Request:
{
  "email": "juan@example.com",
  "password": "SuperSecret123"
}

Response 200 OK:
{
  "session": {
    "access_token": "jwt_token",
    "refresh_token": "refresh_token",
    "expires_in": 15552000
  },
  "user": {
    "id": "uuid",
    "email": "juan@example.com",
    "name": "Juan Pérez",
    "role": "user" | "driver"
  }
}
```

### 7.2.3 Recuperar Contraseña

```typescript
POST /api/auth/forgot-password

Request:
{
  "email": "juan@example.com"
}

Response 200 OK:
{
  "message": "Password reset email sent"
}
```

## 7.3 Endpoints Drivers

### 7.3.1 Listar Conductores Disponibles

```typescript
GET /api/drivers?date=2026-05-30&time=14&max=10

Query Params:
- date: Fecha deseada (YYYY-MM-DD)
- time: Hora deseada (HH:MM en 24h)
- max: Máximo resultados (default: 10)

Response 200 OK:
[
  {
    "id": "uuid",
    "user_id": "uuid",
    "vehicle_make": "Toyota",
    "vehicle_model": "Corolla",
    "vehicle_year": 2020,
    "vehicle_color": "Blanco",
    "license_plate": "ABC-1234",
    "experience_years": 5,
    "bio": "Conductor responsable con 5 años de experiencia",
    "rating_average": 4.85,
    "total_rides": 127,
    "is_available": true,
    "next_availability": "2026-05-30T14:00:00Z"
  }
]
```

### 7.3.2 Crear Disponibilidad

```typescript
POST /api/drivers/availability

Request:
{
  "start_time": "14:00",
  "end_time": "20:00",
  "days": ["monday", "tuesday", "wednesday"]
}

Response 201 Created:
{
  "id": "uuid",
  "driver_id": "uuid",
  "start_time": "14:00",
  "end_time": "20:00",
  "days": ["monday", "tuesday", "wednesday"],
  "is_active": true
}
```

### 7.3.3 Actualizar Estado Disponibilidad

```typescript
POST /api/drivers/{driverId}/toggle-availability

Request:
{
  "is_available": true
}

Response 200 OK:
{
  "is_available": true,
  "message": "You are now available for rides"
}
```

### 7.3.4 Obtener Perfil Conductor

```typescript
GET /api/drivers/{driverId}

Response 200 OK:
{
  "id": "uuid",
  "vehicle_make": "Toyota",
  "vehicle_model": "Corolla",
  "vehicle_year": 2020,
  "vehicle_color": "Blanco",
  "license_plate": "ABC-1234",
  "experience_years": 5,
  "bio": "...",
  "rating_average": 4.85,
  "total_rides": 127,
  "is_available": true,
  "availability": [
    {
      "start_time": "14:00",
      "end_time": "20:00",
      "days": ["monday", "tuesday", "wednesday"]
    }
  ],
  "ratings": [
    {
      "rating": 5,
      "comment": "Excelente servicio",
      "created_at": "2026-05-28T18:00:00Z"
    }
  ]
}
```

## 7.4 Endpoints Rides

### 7.4.1 Crear Solicitud de Traslado

```typescript
POST /api/rides

Request:
{
  "origin": "Av. Reforma 123, Centro, CDMX",
  "destination": "Aeropuerto Internacional",
  "requested_date": "2026-05-30",
  "requested_time": "14:00",
  "ride_type": "personal"  // | "maletas" | "otro"
}

Response 201 Created:
{
  "id": "uuid",
  "user_id": "uuid",
  "origin": "Av. Reforma 123, Centro, CDMX",
  "destination": "Aeropuerto Internacional",
  "requested_date": "2026-05-30",
  "requested_time": "14:00",
  "ride_type": "personal",
  "status": "pending",
  "created_at": "2026-05-29T10:00:00Z"
}
```

### 7.4.2 Obtener Solicitud

```typescript
GET /api/rides/{rideId}

Response 200 OK:
{
  "id": "uuid",
  "user_id": "uuid",
  "origin": "Av. Reforma 123, Centro, CDMX",
  "destination": "Aeropuerto Internacional",
  "requested_date": "2026-05-30",
  "requested_time": "14:00",
  "ride_type": "personal",
  "status": "confirmed",
  "driver_id": "uuid",
  "driver": {
    "name": "Carlos Mendoza",
    "vehicle": "Toyota Corolla",
    "phone": "+521234567890"
  },
  "created_at": "2026-05-29T10:00:00Z",
  "assigned_at": "2026-05-29T10:05:00Z"
}
```

### 7.4.3 Obtener Solicitudes del Usuario

```typescript
GET /api/rides/my-rides?status=pending&date=2026-05-30

Query Params:
- status: pending | confirmed | completed | cancelled
- date: YYYY-MM-DD
- date_from: YYYY-MM-DD (opcional)
- date_to: YYYY-MM-DD (opcional)

Response 200 OK:
[
  {
    "id": "uuid",
    "origin": "...",
    "destination": "...",
    "requested_date": "2026-05-30",
    "requested_time": "14:00",
    "status": "confirmed",
    "driver": {...}
  }
]
```

### 7.4.4 Asignar Conductor a Solicitud

```typescript
POST /api/rides/{rideId}/assign

Request:
{
  "driver_id": "uuid"
}

Response 200 OK:
{
  "ride_id": "uuid",
  "driver_id": "uuid",
  "status": "confirmed",
  "message": "Ride assigned successfully"
}
```

### 7.4.5 Cancelar Solicitud

```typescript
POST /api/rides/{rideId}/cancel

Request:
{
  "reason": "Cancelado por el usuario"  // Opcional
}

Response 200 OK:
{
  "ride_id": "uuid",
  "status": "cancelled",
  "message": "Ride cancelled"
}
```

### 7.4.6 Completar Solicitud

```typescript
POST /api/rides/{rideId}/complete

Request:
{
  "completed_at": "2026-05-30T15:30:00Z"  // Opcional (default: now)
}

Response 200 OK:
{
  "ride_id": "uuid",
  "status": "completed",
  "completed_at": "2026-05-30T15:30:00Z"
}
```

## 7.5 Endpoints Ratings

### 7.5.1 Calificar Conductor

```typescript
POST /api/ratings

Request:
{
  "ride_id": "uuid",
  "rating": 5,
  "comment": "Excelente servicio, muy amable"
}

Response 201 Created:
{
  "id": "uuid",
  "ride_id": "uuid",
  "driver_id": "uuid",
  "rating": 5,
  "comment": "Excelente servicio, muy amable",
  "is_published": true,
  "created_at": "2026-05-30T15:35:00Z",
  "new_rating_average": 4.86  // Actualizado
}
```

### 7.5.2 Obtener Valoraciones del Conductor

```typescript
GET /api/drivers/{driverId}/ratings

Response 200 OK:
[
  {
    "id": "uuid",
    "ride_id": "uuid",
    "rating": 5,
    "comment": "Excelente servicio",
    "created_at": "2026-05-30T15:35:00Z",
    "user_id": "uuid"
  }
]
```

## 7.6 Endpoints Perfil

### 7.6.1 Obtener Perfil del Usuario

```typescript
GET /api/profile

Response 200 OK:
{
  "id": "uuid",
  "email": "juan@example.com",
  "name": "Juan Pérez",
  "phone": "+521234567890",
  "role": "user",
  "created_at": "2026-05-01T10:00:00Z"
}
```

### 7.6.2 Actualizar Perfil

```typescript
PUT /api/profile

Request:
{
  "name": "Juan García",
  "phone": "+521234567899"  // Opcional
}

Response 200 OK:
{
  "id": "uuid",
  "email": "juan@example.com",
  "name": "Juan García",
  "phone": "+521234567899",
  "message": "Profile updated"
}
```

### 7.6.3 Obtener Perfil del Driver

```typescript
GET /api/profile/driver

Response 200 OK:
{
  "vehicle_make": "Toyota",
  "vehicle_model": "Corolla",
  "vehicle_year": 2020,
  "vehicle_color": "Blanco",
  "license_plate": "ABC-1234",
  "experience_years": 5,
  "bio": "Conductor responsable...",
  "rating_average": 4.85,
  "total_rides": 127,
  "is_available": true
}
```

### 7.6.4 Actualizar Perfil del Driver

```typescript
PUT /api/profile/driver

Request:
{
  "vehicle_make": "Toyota",
  "vehicle_model": "Corolla",
  "vehicle_year": 2020,
  "vehicle_color": "Blanco",
  "license_plate": "ABC-1234",
  "experience_years": 5,
  "bio": "Conductor responsable...",
  "is_available": true
}

Response 200 OK:
{
  "message": "Profile updated",
  "is_available": true
}
```

## 7.7 Respuestas de Error

```typescript
// 400 Bad Request
{
  "error": "Validation error",
  "details": [
    {
      "field": "email",
      "message": "Invalid email format"
    }
  ]
}

// 401 Unauthorized
{
  "error": "Unauthorized",
  "message": "Please login to access this resource"
}

// 403 Forbidden
{
  "error": "Forbidden",
  "message": "You don't have permission to access this resource"
}

// 404 Not Found
{
  "error": "Not found",
  "message": "The requested resource was not found"
}

// 422 Unprocessable Entity
{
  "error": "Validation error",
  "details": [
    {
      "field": "password",
      "message": "Password must be at least 8 characters"
    }
  ]
}

// 500 Internal Server Error
{
  "error": "Internal server error",
  "message": "Something went wrong. Please try again later."
}
```

## 7.8 Headers Comunes

```typescript
// Response headers (todos los endpoints)
{
  "Content-Type": "application/json",
  "X-Request-ID": "uuid",
  "Cache-Control": "no-cache, no-store, must-revalidate"
}

// Auth middleware
{
  "session": {
    "user": {
      "id": "uuid",
      "email": "user@example.com"
    }
  }
}
```

## 7.9 Rate Limiting

```typescript
// Endpoints con rate limiting
POST /api/auth/*    → 5 intentos/hora (brute-force protection)
POST /api/rates     → 10 intentos/minuto
GET /api/drivers    → 60 requests/minuto
```

---

*Documento versión 1.0 — Generado para MVP Última Milla Local*
