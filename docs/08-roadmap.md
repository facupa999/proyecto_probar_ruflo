# Roadmap de Desarrollo - ProbarRuflo Última Milla Local

## 8.1 Fases de Desarrollo

### Fase 1: Infraestructura y Autenticación (Semana 1)

| Tarea | Descripción | Tiempo | Dependencias |
|--|--|--|--|
| 1.1 | Configurar proyecto Next.js 14 + Tailwind | 2h | - |
| 1.2 | Configurar Supabase (proyecto gratis) | 1h | - |
| 1.3 | Crear tablas en BD (users, drivers, rides, etc.) | 2h | 1.2 |
| 1.4 | Configurar RLS (Row-Level Security) | 2h | 1.3 |
| 1.5 | Implementar auth (signup/login) | 3h | 1.2 |
| 1.6 | Crear páginas: /login, /register | 3h | 1.5 |
| 1.7 | Dashboard principal (layout) | 2h | 1.6 |
| **Total Fase 1** | | **~15h** | |

### Fase 2: Gestión de Perfil y Disponibilidad (Semana 2)

| Tarea | Descripción | Tiempo | Dependencias |
|--|--|--|--|
| 2.1 | Página dashboard (resumen rides) | 3h | 1.7 |
| 2.2 | Perfil usuario (CRUD) | 3h | 1.7 |
| 2.3 | Toggle "Quiero ser conductor" | 2h | 2.2 |
| 2.4 | Perfil conductor (formulario) | 4h | 2.3 |
| 2.5 | Subir documentos (licencia, seguro) | 3h | 2.4 |
| 2.6 | Disponibilidad: definir bloques horarios | 3h | 2.2 |
| 2.7 | Toggle disponibilidad actual | 2h | 2.6 |
| 2.8 | Validar subido de documentos | 2h | 2.5 |
| **Total Fase 2** | | **~22h** | |

### Fase 3: Catálogo de Conductores (Semana 3)

| Tarea | Descripción | Tiempo | Dependencias |
|--|--|--|--|
| 3.1 | Query: conductores disponibles | 2h | 2.2 |
| 3.2 | Página search conductores | 4h | 3.1 |
| 3.3 | Tarjeta conductor | 2h | 3.2 |
| 3.4 | Grid de conductores | 2h | 3.3 |
| 3.5 | Ficha detalle conductor | 3h | 3.4 |
| 3.6 | Filtros y ordenamiento | 2h | 3.2 |
| 3.7 | Mostrar historial valoraciones | 3h | 3.5 |
| **Total Fase 3** | | **~18h** | |

### Fase 4: Gestión de Solicitudes (Semana 4)

| Tarea | Descripción | Tiempo | Dependencias |
|--|--|--|--|
| 4.1 | Formulario crear solicitud | 4h | 2.8 |
| 4.2 | Página crear ride | 3h | 4.1 |
| 4.3 | Guardar solicitud (pending) | 1h | 4.2 |
| 4.4 | Filtrar conductores por horario | 3h | 3.1 |
| 4.5 | Asignar conductor a solicitud | 2h | 4.4 |
| 4.6 | Mostrar datos contacto conductor | 2h | 4.5 |
| 4.7 | Marcar como completado | 1h | 4.5 |
| 4.8 | Historial solicitudes | 2h | 4.2 |
| **Total Fase 4** | | **~18h** | |

### Fase 5: Valoraciones (Semana 5)

| Tarea | Descripción | Tiempo | Dependencias |
|--|--|--|--|
| 5.1 | Popup post-completado | 3h | 4.8 |
| 5.2 | Formulario 1-5 estrellas | 2h | 5.1 |
| 5.3 | Comentario opcional | 1h | 5.2 |
| 5.4 | Guardar valoración | 1h | 5.3 |
| 5.5 | Calcular promedio automático | 2h | 5.4 |
| 5.6 | Editar valoración (24h) | 2h | 5.4 |
| 5.7 | Ver valoraciones recibidas | 2h | 5.6 |
| **Total Fase 5** | | **~13h** | |

### Fase 6: Mejoras y Testing (Semana 6)

| Tarea | Descripción | Tiempo | Dependencias |
|--|--|--|--|
| 6.1 | Test manual (todos los flows) | 1d | 5.7 |
| 6.2 | Optimizar performance | 1d | 6.1 |
| 6.3 | Mejorar responsive mobile | 1d | 6.1 |
| 6.4 | Dark mode (opcional) | 1d | 6.1 |
| 6.5 | Error handling | 4h | 6.1 |
| 6.6 | Onboarding flows | 2d | 6.4 |
| 6.7 | Documentación básica | 1d | 6.6 |
| **Total Fase 6** | | **~7d** | |

### Fase 7: Despliegue (Semana 7)

| Tarea | Descripción | Tiempo | Dependencias |
|--|--|--|--|
| 7.1 | Deploy a Vercel | 1h | 6.7 |
| 7.2 | Configurar custom domain (opcional) | 2h | 7.1 |
| 7.3 | Configurar Cloudflare DNS | 1h | 7.1 |
| 7.4 | Configurar Google Analytics | 2h | 7.1 |
| 7.5 | Monitorizar primeras horas | 1d | 7.4 |
| **Total Fase 7** | | **~6h** | |

---

## 8.2 Hitos del Roadmap

```
Semana 1  ├─ Infraestructura
          └─ Autenticación
           ↓
Semana 2  ├─ Gestión Perfil
          ├─ Gestión Disponibilidad
          └─ Subir Documentos
           ↓
Semana 3  ├─ Catálogo Conductores
          ├─ Tarjetas + Grid
          └─ Filtros + Ordenamiento
           ↓
Semana 4  ├─ Crear Solicitud
          ├─ Filtrar Disponibles
          ├─ Asignar Conductor
          └─ Mostrar Contacto
           ↓
Semana 5  ├─ Valoraciones
          ├─ Calcular Promedio
          └─ Historial
           ↓
Semana 6  ├─ Testing Manual
          ├─ Performance
          ├─ Mobile
          └─ Mejoras
           ↓
Semana 7  ├─ Despliegue Vercel
          ├─ Cloudflare DNS
          └─ Monitorización
           ↓
MVP COMPLETO!
```

---

## 8.3 Estimación de Tiempo Total

| Fase | Semanas | Horas |
|--|--|--|
| Fase 1 | Semana 1 | ~15h |
| Fase 2 | Semana 2 | ~22h |
| Fase 3 | Semana 3 | ~18h |
| Fase 4 | Semana 4 | ~18h |
| Fase 5 | Semana 5 | ~13h |
| Fase 6 | Semana 6 | ~7d (~56h) |
| Fase 7 | Semana 7 | ~6h |
| **TOTAL** | **7 semanas** | **~146h** |

### 8.3.1 Por Perfil de Desarrollador

| Perfil | Tiempo Estimado |
|--|--|
| Desarrollador Senior | 6-7 semanas (40h/semana) |
| Desarrollador Junior | 8-10 semanas (requiere más revisión) |
| Equipo de 2 personas | 4-5 semanas (paralelo) |

### 8.3.2 Por Plataforma Objetivo

| Plataforma | Ajuste Necesario |
|--|--|
| Web (desktop/mobile) | Tiempo estándar |
| Mobile-first | +1-2 días optimización responsive |
| PWA (addios) | +2-3 días PWA configuration |

---

*Documento versión 1.0 — Generado para MVP Última Milla Local*
