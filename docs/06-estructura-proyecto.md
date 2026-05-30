# Estructura del Proyecto - ProbarRuflo

## 6.1 Estructura de Carpetas Completa

```
proyectoProbarRuflo/
├── docs/                              # Documentación del proyecto
│   ├── 01-analisis-funcional.md       # Análisis funcional
│   ├── 02-requisitos-historias.md     # RF + Historias de Usuario
│   ├── 03-modelo-datos.md             # ER + Índices + Vistas
│   ├── 04-arquitectura.md             # Arquitectura técnica
│   ├── 05-tech-stack.md               # Justificación tecnologías
│   ├── 06-estructura-proyecto.md      # Estructura carpetas
│   ├── 07-api-REST.md                 # Diseño API REST
│   ├── 08-roadmap.md                   # Roadmap de desarrollo
│   └── 09-riesgos.md                   # Riesgos y mitigación
│
├── src/
│   ├── app/
│   │   ├── layout.tsx                 # Root layout (fonts, metadata)
│   │   ├── page.tsx                   # Home/Landing page
│   │   ├── api/
│   │   │   ├── auth/
│   │   │   │   ├── route.ts           # Auth general endpoint
│   │   │   │   ├── signup/
│   │   │   │   │   └── route.ts      # Sign-up endpoint
│   │   │   │   └── login/
│   │   │   │       └── route.ts      # Login endpoint
│   │   │   ├── rides/
│   │   │   │   ├── route.ts           # CRUD rides
│   │   │   │   ├── [id]/
│   │   │   │   │   └── route.ts      # Ride by ID
│   │   │   ├── drivers/
│   │   │   │   ├── route.ts           # List drivers
│   │   │   │   └── [id]/
│   │   │   │       └── route.ts      # Driver by ID
│   │   │   └── ratings/
│   │   │       └── route.ts           # Create ratings
│   │   ├── (public)/                  # Route group: public pages
│   │   │   ├── login/
│   │   │   │   └── page.tsx          # Login page
│   │   │   ├── register/
│   │   │   │   └── page.tsx          # Register page
│   │   │   ├── layout.tsx             # Public layout
│   │   │   └── globals.css
│   │   ├── (protected)/               # Route group: protected pages
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx           # Main dashboard
│   │   │   ├── rider/
│   │   │   │   ├── search/
│   │   │   │   │   └── page.tsx      # Search drivers page
│   │   │   │   └── create/
│   │   │   │       └── page.tsx      # Create ride page
│   │   │   └── driver/
│   │   │       ├── profile/
│   │   │       │   └── page.tsx      # Driver profile page
│   │   │       ├── availability/
│   │   │       │   └── page.tsx     # Availability settings page
│   │   │       └── rides/
│   │   │           └── page.tsx      # Driver's rides list
│   │   ├── layout.tsx                 # Protected layout
│   │   └── globals.css
│   ├── components/
│   │   ├── ui/                        # UI components (shadcn/ui)
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── input.tsx
│   │   │   ├── select.tsx
│   │   │   ├── dropdown-menu.tsx
│   │   │   ├── toast.tsx
│   │   │   └── ...
│   │   ├── rider/                     # Components para usuarios riders
│   │   │   ├── driver-card.tsx        # Tarjeta de conductor
│   │   │   ├── driver-grid.tsx        # Grid de conductores
│   │   │   ├── driver-list.tsx        # Lista de conductores
│   │   │   ├── ride-form.tsx          # Formulario crear ride
│   │   │   ├── rating-popup.tsx       # Popup para calificar
│   │   │   ├── ride-status.tsx        # Estado del ride
│   │   │   └── contact-driver.tsx     # Datos de contacto
│   │   └── driver/                    # Components para conductores
│   │       ├── profile-card.tsx       # Tarjeta de perfil
│   │       ├── availability-form.tsx  # Form horario disponibilidad
│   │       ├── rides-list.tsx         # Lista de mis rides
│   │       ├── my-rating.tsx          # Ver mis valoraciones
│   │       └── vehicle-info.tsx       # Info vehículo
│   ├── lib/
│   │   ├── supabase/
│   │   │   ├── client.ts              # Supabase client (browser)
│   │   │   └── server.ts              # Supabase server client
│   │   ├── utils/
│   │   │   ├── format.ts              # Date/time formatting
│   │   │   ├── cn.ts                  # Class name utility
│   │   │   └── validations.ts         # Utility validations
│   │   └── validation/
│   │       ├── schemas.ts              # Zod schemas
│   │       ├── ride.schema.ts
│   │       ├── driver.schema.ts
│   │       └── rating.schema.ts
│   ├── types/
│   │   └── index.ts                   # TypeScript types
│   ├── middleware.ts                  # Auth middleware
│   ├── components.json                # shadcn/ui config
│   ├── tailwind.config.ts             # Tailwind config
│   └── next.config.js                 # Next.js config
│
├── .env.example                       # Variables environment
├── .env.local                         # Variables local (gitignore)
├── .gitignore                         # Git ignore rules
├── package.json                       # Dependencies + scripts
├── tsconfig.json                      # TypeScript config
├── tailwind.config.ts                 # Tailwind config
├── .eslintrc.json                     # ESLint config
└── README.md                          # Project README
```

## 6.2 Explicación Detallada

### 6.2.1 Carpetas de Rutas (Route Groups)

```typescript
// src/app/(public)/
// Páginas accesibles sin autenticación
// - /login    → Formulario login
// - /register → Formulario registro
// - /         → Home/Landing

// src/app/(protected)/
// Páginas que requieren autenticación
// - /dashboard → Dashboard principal
// - /rider/*   → Funcionalidad rider (buscar, crear ride)
// - /driver/*  → Funcionalidad driver (perfil, disponibilidad, rides)
```

### 6.2.2 Componentes UI (Reusables)

```typescript
// src/components/ui/
// Componentes shadcn/ui (copiar y pegar)
// Cada componente:
//   - Auto-contenido
//   - Accessible
//   - Dark-mode ready
//   - TypeScript typed
```

### 6.2.3 Componentes de Negocio

```typescript
// src/components/rider/
// Componentes para funcionalidad rider
// - driver-card: Tarjeta conductor
// - driver-grid: Grid de conductores
// - ride-form: Form crear ride
// - rating-popup: Popup valoración

// src/components/driver/
// Componentes para funcionalidad driver
// - profile-card: Tarjeta perfil
// - availability-form: Form disponibilidad
// - rides-list: Lista rides
```

### 6.2.4 Libs y Utilities

```typescript
// src/lib/supabase/
// - client.ts: Supabase client para browser
// - server.ts: Supabase server client

// src/lib/validation/
// - schemas.ts: Zod schemas unificados
// - ride.schema.ts: Schema ride
// - driver.schema.ts: Schema driver
```

### 6.2.5 Types TypeScript

```typescript
// src/types/index.ts
// Interfaces y tipos TypeScript
// - User type
// - Driver type
// - Ride type
// - Rating type
// - Availability type
```

---

## 6.3 Configuración Esencial

### 6.3.1 Environment Variables

```bash
# .env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key

# Opcional
RESEND_API_KEY=re_xxxxxxxxxxxxx
RESEND_API_URL=your-resend-url
```

### 6.3.2 Package.json Scripts

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "typecheck": "tsc --noEmit",
    "format": "prettier --write ."
  }
}
```

### 6.3.3 Dependencias

```json
{
  "dependencies": {
    "next": "14.2.0",
    "react": "18.3.0",
    "react-dom": "18.3.0",
    "supabase": "^2.0",
    "zod": "^3.23",
    "clsx": "^2.1.0",
    "tailwind-merge": "^2.5.0"
  },
  "devDependencies": {
    "@types/node": "^22",
    "@types/react": "^18",
    "typescript": "^5",
    "tailwindcss": "^3.4",
    "eslint": "^9"
  }
}
```

---

*Documento versión 1.0 — Generado para MVP Última Milla Local*
