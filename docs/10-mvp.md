# MVP Mínimo Viable - ProbarRuflo Última Milla Local

## 10.1 Visión del MVP

Una plataforma digital que conecta usuarios con conductores independientes para traslados de última milla (menos de 10 km), sin geolocalización, sin tracking GPS, sin procesamiento de pagos integrado, enfocada en simplicidad, transparencia y economía.

---

## 10.2 MVP: Funcionalidades Críticas

### 10.2.1 Como Usuario (Rider)

| Funcionalidad | ¿Por qué? | MVP v1 |
|--|--|--|
| Registrarse con email/GitHub | Acceso rápido | ✅ |
| Ver conductores disponibles | Matching básico | ✅ |
| Filtrar por horario | Disponible ahora | ✅ |
| Ver perfil conductor (nombre, vehículo, puntuación) | Informado para decidir | ✅ |
| Contactar al conductor | Sin app intermedia | ✅ |
| Crear solicitud (origen, destino, hora) | Planificar | ✅ |
| Ver solicitudes en progreso | Tracking simple | ✅ |
| Calificar conductor | Reputación | ✅ |
| Ver mis solicitudes históricas | Transparencia | ✅ |

### 10.2.2 Como Conductor

| Funcionalidad | ¿Por qué? | MVP v1 |
|--|--|--|
| Registrarse/convertirse en conductor | Acceso rápido | ✅ |
| Configurar horarios disponibilidad | Control propio | ✅ |
| Toggle "Disponible/No disponible" | Flexible | ✅ |
| Completar perfil (vehículo, experiencia, descripción) | Ser atractivo | ✅ |
| Subir documentos (opcional en MVP v1) | Seguridad básica | ⚠️ |
| Ver solicitudes asignadas | Transparencia | ✅ |
| Marcar como completado | Flujo simple | ✅ |
| Ver mis valoraciones | Reputación | ✅ |

### 10.2.3 Sistema

| Funcionalidad | ¿Por qué? | MVP v1 |
|--|--|--|
| Autenticación (email/password + Google) | Accesible | ✅ |
| Base de datos relacional (PostgreSQL) | Consistente | ✅ |
| Row-level security | Seguridad | ✅ |
| HTTPS | Privacidad | ✅ |
| Mobile-first responsive | Accesible | ✅ |
| Email de confirmación | Comunicación | ✅ |
| Rate limiting | Seguridad | ✅ |

---

## 10.3 MVP: Funcionalidades NO Incluidas (Out of Scope)

| Funcionalidad | Justificación | Future Release |
|--|--|--|
| Geolocalización en tiempo real | MVP: simplificar | v2 |
| Tracking GPS del viaje | MVP: contacto directo | v2 |
| Procesamiento de pagos integrado | MVP: pago directo entre usuarios/conductores | v2 |
| Push notifications automáticas | MVP: email básico | v2 |
| Chat integrado | MVP: contacto telefónico | v2 |
| Integración con mapas (geocoding) | MVP: texto plano | v2 |
| Validación automática de documentos | MVP: manual (opcional) | v2 |
| Integración con apps de terceros | MVP: standalone | v2 |

---

## 10.4 MVP: Flujos de Usuario (Wireframes Mentales)

### 10.4.1 Flujo de Registro y Primer Ride

```
1. Usuario landea en homepage
   ↓
2. Click en "Registrarse gratis"
   ↓
3. Formulario: nombre, email, contraseña, teléfono
   ↓
4. Click "Registrarse" → Redirige a dashboard
   ↓
5. Dashboard: "Buscar Conductores" botón principal
   ↓
6. Usuario ingresa origen y destino
   ↓
7. App muestra lista de conductores disponibles
   ↓
8. Usuario selecciona conductor
   ↓
9. App muestra datos de contacto
   ↓
10. Usuario llama al conductor
    ↓
11. Tras el viaje, botón "Completar viaje"
    ↓
12. Popup para calificar (1-5 estrellas)
    ↓
13. Usuario publica valoración
```

### 10.4.2 Flujo de Conductor (Disponibilidad)

```
1. Usuario click "Quiero ser conductor"
   ↓
2. Formulario: nombre, vehículo, experiencia
   ↓
3. Upload documentos (opcional v1)
   ↓
4. Definir horarios (ej: 14:00-20:00, Lunes a Viernes)
   ↓
5. Toggle "Quiero estar disponible"
   ↓
6. Usuario aparece en lista de conductores
```

### 10.4.3 Flujo de Solicitud

```
1. Usuario crea solicitud
   ↓
2. Input: origen, destino, fecha, hora
   ↓
3. App guarda en estado "Pendiente"
   ↓
4. App filtra conductores disponibles en ese horario
   ↓
5. Usuario ve lista ordenada por puntuación
   ↓
6. Usuario selecciona conductor
   ↓
7. App muestra: nombre, teléfono del conductor
   ↓
8. App cambia estado a "Confirmado"
   ↓
9. Usuario contacta conductor
   ↓
10. Tras viaje: usuario completa solicitud
```

---

## 10.5 MVP: Arquitectura Mínima

```
┌─────────────────────────────────────┐
│           Next.js App               │
│   (Vercel Edge Functions)           │
└─────────────┬───────────────────────┘
              │
              ↓
┌─────────────────────────────────────┐
│        Supabase                     │
│  ├── PostgreSQL (users, rides...)   │
│  ├── Auth (email/password, Google)  │
│  └── Storage (profile photos)       │
└─────────────┬───────────────────────┘
              │
              ↓
┌─────────────────────────────────────┐
│           Cloudflare                │
│  └── DNS + Rate Limiting            │
└─────────────────────────────────────┘
```

### 10.5.1 Stack MVP

| Componente | Tecnología | Por qué | Costo |
|--|--|--|--|
| Hosting | Vercel | Edge, SSR, Analytics | Gratis (tier) |
| Database | Supabase PostgreSQL | Relacional, RLS, Auth | Gratis (50MB) |
| Storage | Supabase Storage | Profile photos | Gratis |
| Authentication | Supabase Auth | Email/password, OAuth | Gratis |
| Email | Resend | Transactional emails | Gratis (3k/mes) |
| Analytics | Google Analytics 4 | Insights básicos | Gratis |
| DNS | Cloudflare | Gratis + CDN | Gratis |

---

## 10.6 MVP: Métricas de Éxito (v1)

| Métrica | Meta Objetivo v1 | Justificación |
|--|--|--|
| Usuarios registrados | > 50 usuarios activos | Validar interés |
| Conductores activos | > 10 conductores | Cubrir demanda básica |
| Solicitudes completadas | > 20 rides/semana | Validar demanda |
| Puntuación promedio | > 4.0 | Calidad de servicio |
| Tiempo de carga | < 3s | Experiencia usuario |
| Retención usuarios (7d) | > 40% | Engagment |

---

## 10.7 MVP: Plan de Lanzamiento

### Semana 1-2: Desarrollo Core
- Configurar infraestructura (Next.js + Supabase)
- Implementar autenticación
- Crear dashboard básico

### Semana 3: Gestión de Conductores
- Perfil conductor
- Horarios de disponibilidad
- Upload documentos (opcional)

### Semana 4: Gestión de Rides
- Crear solicitud
- Listar conductores disponibles
- Asignar conductor
- Contactar conductor

### Semana 5: Valoraciones
- Calificar conductor
- Historial de valoraciones
- Puntuación promedio

### Semana 6: Testing y Debug
- Test manual de todos los flows
- Optimizar performance
- Fix bugs críticos

### Semana 7: Despliegue
- Deploy a Vercel
- Configurar DNS
- Primeros usuarios beta

---

## 10.8 MVP: Roadmap Posterior

### MVP v1 (Actual)
- Autenticación básica
- Gestión de disponibilidad
- Listado conductores
- Crear solicitudes
- Valoraciones simples

### MVP v2 (Próximo)
- Integración geocoding (mapas)
- Notificaciones push
- Chat básico (opcional)
- Puntuaciones más granulares

### MVP v3 (Futuro)
- Integración Stripe (pagos)
- Geolocalización en tiempo real
- Tracking GPS del viaje
- Analytics avanzados

---

## 10.9 MVP: Consideraciones Financieras

### Costos Mensuales MVP v1

| Servicio | Plan | Costo Mensual |
|--|--|--|
| Vercel | Hobby | $0 (hasta 100k requests) |
| Supabase | Free Tier | $0 (hasta 50MB storage) |
| Resend | Free Tier | $0 (hasta 3k emails/mes) |
| Google Analytics | Free | $0 |
| Cloudflare | Free | $0 |
| Domain | Namecheap/Cloudflare | ~$10/año |
| **TOTAL** | | **~$0-10/mes** |

### Proyección de ROI

```
Mes 1-2 (MVP desarrollo):    $0-10 (infrastructure)
Mes 3 (Lanzamiento):         $0-10
Mes 4+ (Crecimiento):        $10-100/mes (si excede free tiers)
```

---

## 10.10 MVP: Próximos Pasos

1. ✅ Definir proyecto completo (COMPLETADO)
2. ⏳ Configurar repositorio GitHub
3. ⏳ Iniciar desarrollo Fase 1 (Infraestructura)
4. ⏳ Configurar Supabase proyecto
5. ⏳ Crear diseño UI (Figma)
6. ⏳ Desarrollo MVP v1 (6-8 semanas)
7. ⏳ Lanzamiento beta
8. ⏳ Feedback users
9. ⏳ Iterar mejoras
10. ⏳ Scale

---

*Documento versión 1.0 — MVP Última Milla Local*
