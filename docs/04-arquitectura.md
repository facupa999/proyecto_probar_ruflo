# Arquitectura Técnica - ProbarRuflo Última Milla Local

## 4.1 Justificación del Stack Tecnológico

### Principios de Elección
1. **Simplicidad**: Menos tecnologías = menos superficie de falla
2. **Bajo costo**: Todo el stack debe ser gratuito o muy económico en MVP
3. **Velocidad de desarrollo**: Time-to-market rápido
4. **Mantenibilidad**: Código legible por desarrolladores junior
5. **Escalabilidad horizontal**: Capacidad de escalar con demanda

### 4.2 Tecnologías Recomendadas

#### 4.2.1 Frontend
| Tecnología | Por qué | Alternativa |
|--|--|--|
| **Next.js 14+** (App Router) | - SSR/SSG para mejor SEO y performance<br>- Routing automático<br>- Integración fácil con Supabase<br>- Componentes reusables<br>- Mobile-first por defecto | React + Vite (más simple, pero sin SSR)<br>Nuxt.js (alternativa Vue) |

| Límite Técnico | Justificación |
|--|--|
| Max 500 líneas por componente | Mantener código legible<br>Evitar "code smells" de sobre-abstracción |
| Max 300 líneas por archivo | Facilitar revisión de código<br>Evitar archivos gigantes |

#### 4.2.2 Backend
| Tecnología | Por qué | Alternativa |
|--|--|--|
| **Supabase** (PostgreSQL + Auth + Storage) | - Firebase alternative más SQL<br>- Auth built-in (email/password, OAuth)<br>- Realtime subscriptions<br>- Storage para documentos<br>- Row-level security<br>- API auto-generated | Firebase (más prop, pero menos SQL)<br>Airtable (no-scalabile) |

| Componente | Supabase Feature | Por qué |
|--|--|--|
| Base de datos | PostgreSQL | SQL familiar, indexing,_views, triggers |
| Autenticación | Built-in Auth | Email/password, Google, OAuth<br>JWT tokens, sessions<br>MFA opcional |
| Storage | File Storage | Subir documentos<br>Public/protected URLs<br>Image optimization |
| API | RPC/REST | Query direct<br>Generated API<br>Custom functions |
| Realtime | Live Queries | Notificaciones de disponibilidad<br>Estados de solicitudes |

#### 4.2.3 Base de Datos
| Característica | Implementación |
|--|--|
| Motor | PostgreSQL 15+ (vía Supabase) |
| Relacional | Ideal para datos estructurados (users, rides, ratings) |
| Indexes | Parital en todas las tablas clave |
| Row Level Security | Control granular de acceso |
| Triggers | Calculaciones de promedios, validations |
| Views | Vistas útiles para reportes |
| Backup | Automatizado por Supabase (gratis) |

#### 4.2.4 Autenticación
| Método | Implementación | Por qué |
|--|--|--|
| Email/Password | Supabase Auth default | Familiar, universal<br>Reset password built-in |
| OAuth Google | Supabase Auth provider | Login sin contraseña<br>Reducción abandono |
| JWT Tokens | Session management | Stateless<br>Validación en FE simple |
| Refresh Tokens | Rotación automática | Security improvement |
| MFA | Opcional fase 2 | Seguridad adicional |

#### 4.2.5 Despliegue
| Servicio | Por qué | Costo |
|--|--|--|
| **Vercel** | - Integración nativa Next.js<br>- Edge functions<br>- Preview deployments<br>- Gratis para personal<br>- Custom domain gratis | Gratis tier hasta 100k requests/mes |
| **Supabase** | - Hosting gratuito generoso<br>- PostgreSQL incluido<br>- Auth incluido<br>- Storage incluido | Gratis hasta 50MB storage, 50k rows |
| **Cloudflare** | - DNS gratuito<br>- CDN global<br>- Rate limiting<br>- Web analytics | Gratis hasta 100k requests/día |
| **GitHub Actions** | - CI/CD automatizado<br>- Deploy on push<br>- Testing automático | Gratis para repos públicos/privados |
| **Firebase Hosting** | - Opcional para páginas estáticas | Gratis 10GB storage |

#### 4.2.6 Herramientas Complementarias

| Herramienta | Uso | Costo |
|--|--|--|
| **Figma** | Diseño UI/UX | Gratis para personal |
| **Supabase** | - Row-level security<br>- Realtime subscriptions | Gratis tier generoso |
| **Stripe** | Pagos (opcional fase 2) | $0 hasta $1M processing |
| **Resend** | Emails (transactional) | $0 hasta 3k emails/mes |
| **Vercel Analytics** | RUM metrics | Gratis |
| **Google Analytics** | Web analytics | Gratis hasta 100k hits |
| **Cron Job** | - Actualizar disponibilidad<br>- Limpieza de datos | Gratis (via GitHub Actions) |

---

## 4.3 Diagrama de Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                      CLIENTE (USER)                          │
│         ┌──────────────────────────────────────┐            │
│         │  Next.js App (Vercel Edge)           │            │
│         │  - Page Components                    │            │
│         │  - API Routes (if needed)            │            │
│         │  - Client Components                  │            │
│         └──────────────────────────────────────┘            │
│                      │ HTTPS │                                │
└──────────────────────┼───────────────────────────────────────┘
                       │
┌──────────────────────┼───────────────────────────────────────┐
│              LAYER PRESENTACIÓN (Next.js)                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │
│  │   Home   │  │ Driver   │  │ Request  │                  │
│  │  Listing │  │  Profile │  │  Form    │                  │
│  │           │  │          │  │          │                  │
│  │   Search │  │  Contact │  │   Create │                  │
│  └──────────┘  └──────────┘  └──────────┘                  │
└──────────────────────┼───────────────────────────────────────┘
                       │
┌──────────────────────┼───────────────────────────────────────┐
│               LAYER NEGOCIO (Supabase Edge Functions)        │
│  ┌─────────────────────────────────────────────────┐        │
│  │  Supabase Edge Functions                        │        │
│  │  - rating calculation (trigger)                 │        │
│  │  - availability aggregation                      │        │
│  │  - document validation (if custom logic)        │        │
│  └─────────────────────────────────────────────────┘        │
└──────────────────────┼───────────────────────────────────────┘
                       │
┌──────────────────────┼───────────────────────────────────────┐
│              LAYER DATOS (Supabase)                          │
│  ┌───────────────────────────────────────────────────┐      │
│  │  PostgreSQL Database                               │      │
│  │  ├── users                                         │      │
│  │  ├── drivers                                       │      │
│  │  ├── availability                                  │      │
│  │  ├── rides                                         │      │
│  │  ├── ratings                                       │      │
│  │  └── documents                                     │      │
│  └───────────────────────────────────────────────────┘      │
│  ┌───────────────────────────────────────────────────┐      │
│  │  Supabase Storage                                  │      │
│  │  ├── profile_photos                                │      │
│  │  └── driver_documents                               │      │
│  └───────────────────────────────────────────────────┘      │
└──────────────────────┼───────────────────────────────────────┘
                       │
┌──────────────────────┼───────────────────────────────────────┐
│            EXTERNO (Services)                                 │
│  ├── Google OAuth                                             │
│  ├── Email Provider (Resend/Mailgun)                         │
│  └── Stripe (opcional)                                        │
└──────────────────────┼───────────────────────────────────────┘
                       │
┌──────────────────────┼───────────────────────────────────────┐
│                INFRAESTRUCTURA                                │
│  ├── Vercel (hosting + CDN + Edge)                           │
│  ├── Supabase (hosting + DB + Storage + Auth)                │
│  ├── Cloudflare (DNS + CDN)                                   │
│  └── GitHub (source code + CI/CD)                            │
└──────────────────────────────────────────────────────────────┘
```

---

## 4.4 Flujo de Datos

### 4.4.1 Registro de Usuario

```
Usuario → Formulario Next.js
     ↓
     POST /api/auth/signup { name, email, password }
     ↓
Supabase Auth
     ↓
     JWT issued
     ↓
     User record created in Supabase.users
     ↓
     Email confirmation sent (optional)
     ↓
     Redirect to /dashboard
```

### 4.4.2 Crear Disponibilidad Conductor

```
Conductor → Toggle "Disponible" + definir horarios
     ↓
     INSERT INTO availability (driver_id, start_time, end_time, days, is_active)
     ↓
     Row-level security check (driver == authenticated)
     ↓
     Transaction completed
     ↓
     Realtime subscription broadcast
```

### 4.4.3 Buscar Conductores Disponibles

```
Usuario → POST /api/driver/list { date, time }
     ↓
     SELECT d.*, 
      (SELECT start_time FROM availability 
       WHERE driver_id = d.id AND is_active = true
       ORDER BY start_time DESC LIMIT 1) as next_availability
   FROM drivers d
   WHERE d.is_available = true
     ↓
     Filter: availability overlaps with requested time
     ↓
     Order BY: rating_average DESC
     ↓
     Return: max 10 conductores
```

### 4.4.4 Crear Solicitud

```
Usuario → POST /api/rides { origin, destination, date, time }
     ↓
     INSERT INTO rides (user_id, origin, destination, requested_date, requested_time, status='pending')
     ↓
     Row-level security check
     ↓
     Trigger: ride_created (opcional: notification)
     ↓
     Return: ride_id
```

### 4.4.5 Filtrar Conductores para Solicitud

```
POST /api/rides/{ride_id}/available-drivers
     ↓
     Input: ride.date, ride.time
     ↓
     Query: 
       SELECT d.*, next_availability
       FROM drivers d
       JOIN availability a ON d.id = a.driver_id
       WHERE d.is_available = true
         AND a.is_active = true
         AND a.start_time <= requested_time
         AND a.end_time > requested_time
       ORDER BY d.rating_average DESC
     ↓
     Return: list of available drivers
```

### 4.4.6 Asignar Conductor

```
Usuario → SELECT driver → POST /api/rides/{ride_id}/assign
     ↓
     UPDATE rides SET driver_id = selected_driver, status = 'confirmed', assigned_at = NOW()
     ↓
     WHERE id = ride_id
     ↓
     Notification sent
     ↓
     Contact data shown
```

### 4.4.7 Crear Valoración

```
Usuario → POST /api/ratings { ride_id, rating, comment }
     ↓
     INSERT INTO ratings (ride_id, driver_id, user_id, rating, comment, is_published)
     ↓
     Trigger: recalculate_rating
     ↓
     UPDATE drivers SET 
       rating_average = (SELECT AVG(rating) FROM ratings WHERE driver_id = driver.id),
       total_rides = total_rides + 1
     WHERE id = driver_id
     ↓
     Return: new rating_average
```

---

## 4.5 Seguridad

### 4.5.1 Row-Level Security (RLS)

```sql
-- Habilitar RLS en todas las tablas
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE drivers ENABLE ROW LEVEL SECURITY;
ALTER TABLE availability ENABLE ROW LEVEL SECURITY;
ALTER TABLE rides ENABLE ROW LEVEL SECURITY;
ALTER TABLE ratings ENABLE ROW LEVEL SECURITY;
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

-- Política: Usuarios pueden leer todos los drivers disponibles
CREATE POLICY "Drivers public list" ON drivers
  FOR SELECT
  USING (true);

-- Política: Usuarios pueden crear sus propios rides
CREATE POLICY "Users create own rides" ON rides
  FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Políticos: Usuarios pueden editar sus propios rides
CREATE POLICY "Users edit own rides" ON rides
  FOR SELECT
  USING (auth.uid() = user_id);

-- Políticos: Usuarios pueden borrar sus propios rides
CREATE POLICY "Users delete own rides" ON rides
  FOR DELETE
  USING (auth.uid() = user_id);
```

### 4.5.2 Autenticación

```
- JWT expiring en 30 días
- Refresh tokens rotativos
- Passwords hash con bcrypt
- Rate limiting en endpoints de auth
- HTTPS obligatorio
- HSTS headers
```

### 4.5.3 Validación de Inputs

```javascript
// Next.js middleware
export const config = { api: { bodyParser: false } }; // Next.js 14+

// RLS policies implement validation
// Input validation en frontend (Zod)
// Input validation en backend (Supabase functions)
```

---

## 4.6 Performance

### 4.6.1 Optimizaciones Next.js

```javascript
// App Router: Server Components por defecto
export default function HomePage() {
  // Data fetching server-side
  const drivers = await fetch('/api/driver/list');
  return <Dashboard drivers={drivers} />; // SSR
}

// Client Components: Solo interactividad
"use client";
export const SearchBar = () => { /* client only */ }
```

### 4.6.2 Caching

```
- Next.js ISR para listings (revalidate: 300s)
- Supabase caching (default 5min para queries)
- CDN caching en Vercel
- Database connection pooling
```

### 4.6.3 Índices de Performance

```sql
-- Available drivers
CREATE INDEX idx_drivers_available ON drivers (is_available, rating_average);
CREATE INDEX idx_availability_active ON availability (is_active, start_time, end_time);

-- Ride requests
CREATE INDEX idx_rides_pending ON rides (status, requested_date, requested_time);

-- Ratings
CREATE INDEX idx_ratings_driver ON ratings (driver_id, rating);
```

---

*Documento versión 1.0 — Generado para MVP Última Milla Local*
