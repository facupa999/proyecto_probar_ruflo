# Modelo de Datos - ProbarRuflo

## 3.1 Entidades y Atributos

### 3.1.1 Usuarios

| Atributo | Tipo | Obligatorio | Descripción |
|----------|------|-------------|-------------|
| id | UUID | Sí | Identificador único |
| email | varchar(255) | Sí | Email único del usuario |
| password_hash | varchar | Sí | Hash de contraseña (bcrypt/argon2) |
| full_name | varchar(100) | No | Nombre completo del usuario |
| phone | varchar(20) | No | Teléfono con código de país |
| photo_url | varchar(500) | No | URL de foto de perfil |
| role | enum | Sí | 'user' \| 'driver' \| 'admin' |
| is_active | boolean | Sí | Estado de cuenta |
| created_at | timestamp | Sí | Fecha de creación |
| updated_at | timestamp | Sí | Última actualización |
| last_login_at | timestamp | No | Último inicio de sesión |

### 3.1.2 Conductores (subtabla de Usuarios)

| Atributo | Tipo | Obligatorio | Descripción |
|----------|------|-------------|-------------|
| vehicle_make | varchar(100) | No | Marca del vehículo |
| vehicle_model | varchar(100) | No | Modelo del vehículo |
| vehicle_year | integer | No | Año del vehículo |
| vehicle_color | varchar(50) | No | Color del vehículo |
| license_plate | varchar(20) | No | Placa del vehículo |
| experience_years | integer | No | Años de experiencia |
| bio | text | No | Descripción del servicio |
| rating_average | decimal(3,2) | Sí | Puntuación promedio |
| total_rides | integer | Sí | Total de traslados completados |
| is_available | boolean | Sí | Disponible para trabajo actual |

### 3.1.3 Disponibilidad de Conductores

| Atributo | Tipo | Obligatorio | Descripción |
|----------|------|-------------|-------------|
| id | UUID | Sí | Identificador único |
| driver_id | UUID | Sí | FK a conductores |
| start_time | time | Sí | Hora de inicio |
| end_time | time | Sí | Hora de fin |
| days | varchar | No | Días (monday,tuesday,...) |
| is_active | boolean | Sí | Bloque activo |
| created_at | timestamp | Sí | Fecha de creación |

### 3.1.4 Solicitudes

| Atributo | Tipo | Obligatorio | Descripción |
|----------|------|-------------|-------------|
| id | UUID | Sí | Identificador único |
| user_id | UUID | Sí | FK a usuarios |
| driver_id | UUID | No | FK a conductor asignado |
| origin | text | Sí | Origen del traslado |
| destination | text | Sí | Destino del traslado |
| requested_date | date | Sí | Fecha solicitada |
| requested_time | time | Sí | Hora solicitada |
| ride_type | varchar(50) | No | Tipo: 'personal' \| 'maletas' \| 'otro' |
| status | enum | Sí | 'pending' \| 'confirmed' \| 'completed' \| 'cancelled' |
| assigned_at | timestamp | No | Timestamp de asignación |
| completed_at | timestamp | No | Timestamp de completado |
| created_at | timestamp | Sí | Fecha de creación |

### 3.1.5 Valoraciones

| Atributo | Tipo | Obligatorio | Descripción |
|----------|------|-------------|-------------|
| id | UUID | Sí | Identificador único |
| ride_id | UUID | Sí | FK a solicitud |
| driver_id | UUID | Sí | FK a conductor |
| user_id | UUID | Sí | FK a usuario que califica |
| rating | integer | Sí | Puntuación 1-5 |
| comment | text | No | Comentario opcional |
| is_published | boolean | Sí | Valoración visible |
| created_at | timestamp | Sí | Fecha de valoración |

### 3.1.6 Documentos (Conductores)

| Atributo | Tipo | Obligatorio | Descripción |
|----------|------|-------------|-------------|
| id | UUID | Sí | Identificador único |
| driver_id | UUID | Sí | FK a conductor |
| document_type | enum | Sí | 'license' \| 'insurance' \| 'vehicle_registration' |
| file_url | varchar(500) | Sí | URL del archivo |
| file_type | varchar(50) | Sí | Tipo MIME del archivo |
| status | enum | Sí | 'pending' \| 'approved' \| 'rejected' |
| review_notes | text | No | Notas del revisor |
| reviewed_at | timestamp | No | Fecha de revisión |
| reviewed_by | UUID | No | ID del revisor (admin) |

---

## 3.2 Diagrama Entidad-Relación (ER)

```
┌─────────────────┐         ┌─────────────────┐
│     User        │         │   Availability  │
├─────────────────┤         ├─────────────────┤
│ id (PK)         │         │ id (PK)         │
│ email (U)       │         │ driver_id (FK)  │
│ password_hash   │         │ start_time      │
│ full_name       │         │ end_time        │
│ phone           │         │ days            │
│ photo_url       │         │ is_active       │
│ role            │         │                 │
│ created_at      │         │ created_at      │
└────────┬────────┘         └────────┬────────┘
         │ (1)                      │ (1..n)
         │                           │
         │ (1)                       │
         ▼                           ▼
┌─────────────────┐         ┌─────────────────┐
│   Driver        │         │    Ride         │
├─────────────────┤         ├─────────────────┤
│ id (PK)         │         │ id (PK)         │
│ user_id (FK)    │         │ user_id (FK)    │
│ full_name       │         │ driver_id (FK)  │
│ vehicle_make    │         │ origin          │
│ vehicle_model   │         │ destination     │
│ vehicle_year    │         │ requested_date  │
│ vehicle_color   │         │ requested_time  │
│ license_plate   │         │ ride_type       │
│ experience_years│         │ status          │
│ bio             │         │ assigned_at     │
│ rating_avg      │         │ completed_at    │
│ total_rides     │         │ created_at      │
│ is_available    │         └────────┬────────┘
└────────┬────────┘                  │ (1)
         │ (1)                       │ (n)
         │                           │ (1)
         │                           │
         ▼                           ▼
┌─────────────────┐         ┌─────────────────┐
│   Rating        │         │   Document      │
├─────────────────┤         ├─────────────────┤
│ id (PK)         │         │ id (PK)         │
│ ride_id (FK)    │         │ driver_id (FK)  │
│ driver_id (FK)  │         │ document_type   │
│ user_id (FK)    │         │ file_url        │
│ rating          │         │ file_type       │
│ comment         │         │ status          │
│ is_published    │         │ reviewed_at     │
│ created_at      │         │ reviewed_by     │
└─────────────────┘         └─────────────────┘
```

---

## 3.3 Relaciones

### 3.3.1 User → Driver (1:1)
- **Relación**: Un usuario puede ser conductor de su propio vehículo
- **Cardinalidad**: 0..1 a 0..1 (un usuario puede ser o no conductor)
- **Tipo**: Polimórfico (tabla hija opcional para drivers)

### 3.3.2 Driver → Availability (1:n)
- **Relación**: Un conductor puede tener múltiples bloques de disponibilidad
- **Cardinalidad**: 1 a muchos
- **Integridad referencial**: FK driver_id en Availability

### 3.3.3 User → Ride (1:n)
- **Relación**: Un usuario puede crear múltiples solicitudes
- **Cardinalidad**: 1 a muchos
- **Integridad referencial**: FK user_id en Ride

### 3.3.4 Driver → Ride (1:1 opcional)
- **Relación**: Un conductor puede ser asignado a una solicitud
- **Cardinalidad**: 1 a 0..1 (no todos los riders tienen driver asignado)
- **Integridad referencial**: FK driver_id en Ride (nullable)

### 3.3.5 Ride → Rating (1:1 opcional)
- **Relación**: Una ride puede recibir una valoración
- **Cardinalidad**: 1 a 0..1 (no todas las rides son valoradas)
- **Integridad referencial**: FK ride_id en Rating

### 3.3.6 Driver → Document (1:n)
- **Relación**: Un conductor puede tener múltiples documentos
- **Cardinalidad**: 1 a 3 (license, insurance, vehicle_registration)
- **Integridad referencial**: FK driver_id en Document

---

## 3.4 Índices Recomendados

```sql
-- Usuarios
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_active ON users(is_active);

-- Conductores
CREATE INDEX idx_drivers_available ON drivers(is_available, rating_average);
CREATE INDEX idx_drivers_vehicle ON drivers(vehicle_make, vehicle_model);

-- Disponibilidad
CREATE INDEX idx_availability_driver ON availability(driver_id);
CREATE INDEX idx_availability_active ON availability(is_active);
CREATE INDEX idx_availability_time ON availability(start_time, end_time);

-- Solicitudes
CREATE INDEX idx_rides_user ON rides(user_id);
CREATE INDEX idx_rides_status ON rides(status);
CREATE INDEX idx_rides_date ON rides(requested_date);
CREATE INDEX idx_rides_assigned ON rides(driver_id);

-- Valoraciones
CREATE INDEX idx_ratings_driver ON ratings(driver_id);
CREATE INDEX idx_ratings_ride ON ratings(ride_id);
CREATE INDEX idx_ratings_user ON ratings(user_id);

-- Documentos
CREATE INDEX idx_documents_driver ON documents(driver_id);
CREATE INDEX idx_documents_status ON documents(driver_id, status);
```

---

## 3.5 Vistas Útiles

```sql
-- Vista de conductores con disponibilidad activa
CREATE VIEW v_active_drivers AS
SELECT 
    d.id,
    d.user_id,
    d.vehicle_make,
    d.vehicle_model,
    d.vehicle_year,
    d.vehicle_color,
    d.license_plate,
    d.experience_years,
    d.rating_average,
    d.total_rides,
    d.is_available,
    MIN(av.start_time) as next_available,
    MAX(av.end_time) as last_available
FROM drivers d
JOIN availability av ON d.id = av.driver_id
WHERE d.is_available = true
  AND d.is_available = true
  AND av.is_active = true
GROUP BY d.id, d.user_id, d.vehicle_make, d.vehicle_model,
         d.vehicle_year, d.vehicle_color, d.license_plate,
         d.experience_years, d.rating_average, d.total_rides;

-- Vista de solicitudes pendientes
CREATE VIEW v_pending_rides AS
SELECT 
    r.id,
    r.user_id,
    r.origin,
    r.destination,
    r.requested_date,
    r.requested_time,
    r.ride_type,
    r.status,
    u.full_name as requester_name,
    u.phone as requester_phone
FROM rides r
JOIN users u ON r.user_id = u.id
WHERE r.status = 'pending';

-- Vista de estadísticas de conductor
CREATE VIEW v_driver_stats AS
SELECT 
    d.id,
    d.vehicle_make,
    d.vehicle_model,
    d.vehicle_year,
    d.vehicle_color,
    d.experience_years,
    d.rating_average,
    d.total_rides,
    COUNT(r.id) as rides_completed,
    AVG(r.rating) as recent_rating_avg
FROM drivers d
LEFT JOIN rides r ON d.id = r.driver_id AND r.status = 'completed'
LEFT JOIN rating rgt ON r.id = rgt.ride_id
GROUP BY d.id, d.vehicle_make, d.vehicle_model, d.vehicle_year,
         d.vehicle_color, d.experience_years, d.rating_average, d.total_rides;
```

---

*Documento versión 1.0 — Generado para MVP Última Milla Local*
