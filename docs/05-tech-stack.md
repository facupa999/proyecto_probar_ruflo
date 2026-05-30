# Stack Tecnológico y Estructura de Proyecto

## 5.1 Justificación del Stack

### 5.1.1 Principios de Selección

| Principio | Aplicación |
|--|--|
| **Simplicidad** | Menos dependencias = menos superficie de ataque |
| **Bajo costo** | Gratis tier suficiente para MVP |
| **Velocidad** | Componentes pre-construidos (Supabase Auth, Next.js) |
| **Mantenibilidad** | Código TypeScript + ESLint + Prettier |
| **Escalabilidad** | Arqituctura serverless + CDN |

### 5.2 Tecnologías por Categoría

#### 5.2.1 Frontend

```json
{
  "nextjs": {
    "name": "Next.js 14+ (App Router)",
    "why": [
      "React framework con SSR/SSG built-in",
      "Router automático con layout support",
      "API routes nativas (opcional)",
      "Optimización de rendimiento automática",
      "Mobile-first responsive por defecto"
    ],
    "alternatives": [
      {
        "name": "React + Vite",
        "pros": ["Más simple", "Faster dev"],
        "cons": ["Sin SSR", "Routing manual"]
      },
      {
        "name": "Nuxt.js",
        "pros": ["Vue framework", "Similar features"],
        "cons": ["Ecosistema más pequeño"]
      }
    ]
  },
  
  "framework": {
    "name": "React 18+",
    "why": [
      "Component-based architecture",
      "Hooks modernos (useState, useEffect)",
      "Conocido por la mayoría de devs",
      "Componentes reusables"
    ]
  },
  
  "state": {
    "name": "Zustand (opcional)",
    "why": [
      "Simplificado Redux",
      "Minimalist",
      "Perfecto para MVP"
    ],
    "alternatives": [
      {
        "name": "Context API",
        "why": ["Sin deps adicionales", "Suficiente para MVP"]
      }
    ]
  },
  
  "validation": {
    "name": "Zod",
    "why": [
      "Schema validation",
      "Type-safe con TypeScript",
      "Error messages claros",
      "Perfecto para Zod"
    ]
  },
  
  "ui": {
    "name": "shadcn/ui (Radix UI)",
    "why": [
      "Componentes accesibles",
      "Sin UI library pesada",
      "Copiar y pegar componentes",
      "Dark mode built-in"
    ],
    "alternatives": [
      {
        "name": "Tailwind + Headless UI",
        "why": ["Similar", "Más configuración"]
      },
      {
        "name": "MUI",
        "why": ["Componentes pre-construidos", "Más pesado"]
      }
    ]
  },
  
  "styling": {
    "name": "Tailwind CSS",
    "why": [
      "Utility-first CSS",
      "Rápido prototipar",
      "Mobile-first por defecto",
      "Diseño responsive fácil"
    ]
  }
}
```

#### 5.2.2 Backend

```json
{
  "supabase": {
    "name": "Supabase",
    "why": [
      "PostgreSQL hosting",
      "Auth built-in (email/password, OAuth)",
      "Storage para archivos",
      "Realtime subscriptions",
      "Row-level security",
      "API auto-generated"
    ],
    "alternatives": [
      {
        "name": "Firebase",
        "why": [
        "Hosting + Auth + Storage",
        "No-SQL (Firestore)",
        "Más prop",
        "Menos SQL"
      },
      {
        "name": "Auth0",
        "why": [
        "Specialized auth",
        "Más caro",
        "Overkill para MVP"
      }]
    ]
  }
}
```

#### 5.2.3 Base de Datos

```json
{
  "postgresql": {
    "name": "PostgreSQL (vía Supabase)",
    "why": [
      "Relational model perfecto para datos de riders",
      "SQL familiar para devs",
      "Indexing y optimization automático",
      "Full-text search",
      "JSONB para datos semiestructurados"
    ],
    "alternatives": [
      {
        "name": "MySQL",
        "why": ["Alternativa relacional", "Menos features"]
      },
      {
        "name": "MongoDB",
        "why": ["No-SQL flexible", "Sin relaciones"]
      }
    ]
  }
}
```

#### 5.2.4 Autenticación

```json
{
  "auth": {
    "name": "Supabase Auth",
    "why": [
      "Email/password built-in",
      "Google OAuth incluido",
      "JWT tokens automáticos",
      "Session management",
      "Password reset automático"
    ],
    "methods": [
      "Email/Password (default)",
      "Google OAuth (recomendado)",
      "Magic link (opcional)"
    ]
  }
}
```

#### 5.2.5 Despliegue

```json
{
  "vercel": {
    "name": "Vercel",
    "why": [
      "Hosting Next.js nativo",
      "Preview deployments",
      "Edge functions",
      "Analytics incluidos",
      "Free tier generoso"
    ],
    "alternatives": [
      {
        "name": "Netlify",
        "why": ["Similar", "Menos features"]
      },
      {
        "name": "Railway",
        "why": ["Serverless containers", "Más caro"]
      }
    ]
  },
  
  "cloudflare": {
    "name": "Cloudflare Pages/DNS",
    "why": [
      "DNS gratuito",
      "CDN global",
      "Rate limiting",
      "Analytics"
    ]
  }
}
```

#### 5.2.6 Herramientas Complementarias

```json
{
  "figma": {
    "name": "Figma",
    "usage": "Diseño UI/UX",
    "cost": "Free para personal"
  },
  
  "resend": {
    "name": "Resend",
    "usage": "Email transactional",
    "why": "Más fácil que SMTP",
    "cost": "$0 hasta 3k emails/mes"
  },
  
  "stripe": {
    "name": "Stripe",
    "usage": "Pagos (fase 2)",
    "cost": "$0 hasta $1M processing"
  },
  
  "google-analytics": {
    "name": "Google Analytics 4",
    "usage": "Web analytics",
    "cost": "Free hasta 100k hits"
  }
}
```

---

## 5.3 Estructura de Carpetas

```
proyectoProbarRuflo/
├── docs/
│   ├── 01-analisis-funcional.md          # Análisis funcional completo
│   ├── 02-requisitos-historias.md        # RF + Historias
│   ├── 03-modelo-datos.md                 # ER + Índices
│   ├── 04-arquitectura.md                 # Arquitectura técnica
│   ├── 05-tech-stack.md                   # Tecnologías
│   ├── 06-estructura-proyecto.md          # Estructura carpetas
│   ├── 07-api-REST.md                      # Diseño API
│   ├── 08-roadmap.md                       # Roadmap de desarrollo
│   └── 09-riesgos.md                       # Riesgos y mitigación
│
├── src/
│   ├── app/
│   │   ├── layout.tsx                     # Root layout (metadata, fonts)
│   │   ├── page.tsx                       # Home page
│   │   ├── api/
│   │   │   ├── auth/
│   │   │   │   ├── route.ts               # Auth endpoints
│   │   │   │   ├── signup/
│   │   │   │   │   └── route.ts
│   │   │   │   └── login/
│   │   │   │       └── route.ts
│   │   │   ├── rides/
│   │   │   │   ├── route.ts               # CRUD rides
│   │   │   │   ├── [id]/
│   │   │   │       └── route.ts           # Ride by ID
│   │   │   ├── drivers/
│   │   │   │   ├── route.ts               # List drivers
│   │   │   │   └── [id]/
│   │   │   │       └── route.ts           # Driver by ID
│   │   │   └── ratings/
│   │   │       └── route.ts               # Create ratings
│   │   ├── (public)/                      # Public pages
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   ├── register/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── (protected)/                   # Protected pages
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx               # Main dashboard
│   │   │   ├── rider/
│   │   │   │   ├── search/                # Search drivers
│   │   │   │   │   └── page.tsx
│   │   │   │   └── create/
│   │   │   │       └── page.tsx           # Create ride
│   │   │   └── driver/
│   │   │       ├── profile/
│   │   │       │   └── page.tsx           # Driver profile
│   │   │       ├── availability/
│   │   │       │   └── page.tsx           # Availability settings
│   │   │       └── rides/
│   │   │           └── page.tsx           # Driver's rides
│   │   ├── globals.css                    # Global styles
│   │   └── layout.tsx                     # Protected layout
│   ├── components/
│   │   ├── ui/                            # UI components (shadcn)
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── card.tsx
│   │   │   ├── dialog.tsx
│   │   │   └── ...
│   │   ├── rider/
│   │   │   ├── driver-card.tsx            # Driver listing card
│   │   │   ├── driver-list.tsx            # Driver grid
│   │   │   ├── ride-form.tsx              # Create ride form
│   │   │   └── rating-popup.tsx           # Post-ride rating
│   │   └── driver/
│   │       ├── profile-card.tsx           # Driver profile
│   │       ├── availability-form.tsx      # Availability settings
│   │       └── rides-list.tsx             # Driver's rides
│   ├── lib/
│   │   ├── supabase/
│   │   │   ├── client.ts                   # Supabase client
│   │   │   └── server.ts                   # Server client
│   │   ├── utils/
│   │   │   └── format.ts                   # Date/time formatting
│   │   └── validation/
│   │       └── schemas.ts                  # Zod schemas
│   ├── types/
│   │   └── index.ts                        # TypeScript types
│   └── middleware.ts                       # Auth middleware
│
├── public/
│   └── favicon.ico
│
├── .env                                    # Environment variables
├── .gitignore                             # Git ignore rules
├── next.config.js                         # Next.js config
├── package.json                           # Dependencies
├── tsconfig.json                          # TypeScript config
├── tailwind.config.js                     # Tailwind config
└── README.md                              # Project documentation
```

### 5.3.1 Explicación de Carpetas

| Carpeta | Contenido | Por qué aquí |
|--|--|--|
| `src/app/` | Next.js App Router | Routing automático con file-system |
| `src/app/api/` | API Routes | Endpoints custom (si needed) |
| `src/app/(public)/` | Páginas públicas | Auth, landing pages |
| `src/app/(protected)/` | Páginas protegidas | Requieren sesión |
| `src/components/ui/` | UI components | Componentes reusables |
| `src/components/rider/` | Components rider | Funcionalidad usuario |
| `src/components/driver/` | Components driver | Funcionalidad conductor |
| `src/lib/supabase/` | Supabase clients | Client/server clients |
| `src/lib/validation/` | Zod schemas | Schema validation |
| `docs/` | Documentación | Análisis, RFC, roadmap |

---

*Documento versión 1.0 — Generado para MVP Última Milla Local*
