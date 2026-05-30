# Análisis de Riesgos y Mitigación - ProbarRuflo

## 9.1 Matriz de Riesgos

| ID | Riesgo | Impacto | Probabilidad | Mitigación |
|--|--|--|--|--|
| R-01 | Sobreingeniería | Alto | Medio | - Priorizar MVP<br>- Evitar microservicios<br>- Usar componentes pre-construidos |
| R-02 | Costos inesperados | Medio | Medio | - Usar free tiers<br>- Monitorear uso<br>- Plan de escalado |
| R-03 | Seguridad (datos usuarios) | Alto | Bajo | - HTTPS obligatorio<br>- JWT con bcrypt<br>- Rate limiting<br>- RLS enabled |
| R-04 | Performance lento | Medio | Medio | - Índices DB<br>- Caching<br>- Códigos lazy loading |
| R-05 | Usuarios inactivos | Medio | Alto | - Email engagement<br>- Push notifications<br>- Onboarding smooth |
| R-06 | Conductores fraudulentos | Medio | Medio | - Validar documentos<br>- Revisión manual opcional<br>- Puntuaciones bajas |
| R-07 | Conflictos usuario-driver | Medio | Medio | - Clarificar términos<br>- Comunicación clara<br>- Contactos directos |
| R-08 | Disponibilidad inconsistente | Bajo | Alto | - UI honesta<br>- Mostrar horarios<br>- Timeout claro |
| R-09 | Cambios de requerimiento | Medio | Alto | - Documentar bien<br>- Versionado<br>- Feedback loop |
| R-10 | Escalabilidad limitada | Medio | Medio | - Serverless<br>- CDNs<br>- Monitoreo |

---

## 9.2 Riesgos Técnicos Detallados

### R-01: Sobreingeniería

**Descripción:** Implementar características no necesarias que complican el MVP.

**Impacto:** Alto (tiempo + costo)

**Mitigación:**
```
✅ MVP strict: Solo lo esencial
✅ No geolocalización en MVP
✅ Sin tracking GPS
✅ Sin pagos integrados (v1)
✅ Validar con usuarios reales antes de añadir
```

### R-02: Costos Inesperados

**Descripción:** Exceder free tiers de proveedores cloud.

**Impacto:** Medio

**Mitigación:**
```
✅ Monitorear Vercel usage
✅ Supervisar Supabase queries
✅ CDN gratuito (Cloudflare)
✅ Google Analytics free tier
✅ Resend free tier
```

### R-03: Seguridad

**Descripción:** Vulnerabilidades de seguridad o fugas de datos.

**Impacto:** Alto

**Mitigación:**
```
✅ HTTPS obligatorio (Vercel)
✅ JWT tokens (30 días)
✅ Password bcrypt
✅ RLS policies
✅ Input validation
✅ Rate limiting (5 intentos)
✅ HSTS headers
✅ Never commit .env
```

### R-04: Performance

**Descripción:** Aplicación lenta o caída de performance.

**Impacto:** Medio

**Mitigación:**
```
✅ Caching Next.js ISR
✅ Supabase connection pooling
✅ CDN Vercel
✅ Lazy loading componentes
✅ Image optimization
✅ Índices DB apropiados
```

### R-05: Usuarios Inactivos

**Descripción:** Usuarios abandonan el app rápidamente.

**Impacto:** Medio → Alto (afecta negocio)

**Mitigación:**
```
✅ Onboarding en < 3 pasos
✅ Registro rápido (Google OAuth)
✅ Sin fricciones en flows
✅ Email engagement (welcome, tips)
✅ Dashboard personalizable
✅ Notificaciones de nuevas solicitudes
```

### R-06: Conductores Fraudulentos

**Descripción:** Conductores falsos o con documentos inválidos.

**Impacto:** Medio

**Mitigación:**
```
✅ Validación de documentos (opcional: manual)
✅ Verificación de puntuación
✅ Revisión de licencia/seguro
✅ Reportar usuarios sospechosos
✅ Bloqueo automático si rating < X
```

### R-07: Conflictos Usuario-Driver

**Descripción:** Malentendidos o insatisfacción tras el servicio.

**Impacto:** Medio

**Mitigación:**
```
✅ Descripción clara del servicio
✅ Comunicación directa (teléfono)
✅ Instrucciones claras
✅ Feedback post-ride
✅ Valoración para ambos lados
```

### R-08: Disponibilidad Inconsistente

**Descripción:** Conductores no disponibles cuando prometido.

**Impacto:** Bajo

**Mitigación:**
```
✅ UI honesta (mostrar horarios reales)
✅ Timeout de solicitud
✅ "Conductor ocupado" message
✅ Re-assign automático (opcional)
```

---

## 9.3 Riesgos de Negocio

### R-11: Demanda Baja

**Descripción:** Poca demanda de servicio de última milla.

**Impacto:** Medio

**Mitigación:**
```
✅ Validar mercado antes de scale
✅ Enfocarse en zona específica
✅ Campañas de marketing local
✅ Partnerships con negocios locales
```

### R-12: Competencia

**Descripción:** Servicios similares más establecidos (Uber, Didi, etc.)

**Impacto:** Medio

**Mitigación:**
```
✅ Enfocarse en última milla (nichos)
✅ Precio más bajo
✅ Simplicidad
✅ Community building
```

### R-13: Abandono de Conductores

**Descripción:** Conductores dejan de trabajar.

**Impacto:** Medio → Alto

**Mitigación:**
```
✅ Sencillo onboarding
✅ Sin fees (opcional: pago directo)
✅ Flexibilidad horaria
✅ Comunidad de conductores
```

### R-14: Escalabilidad

**Descripción:** Aplicación no escala con demanda.

**Impacto:** Medio

**Mitigación:**
```
✅ Serverless (auto-scale)
✅ CDN global
✅ Database scaling (Supabase)
✅ Monitoreo performance
✅ Plan de escalado
```

---

## 9.4 Plan de Emergencia

### R-15: Plan de Rollback

```
✅ Versionado de deployments (Vercel)
✅ Feature flags (opcional)
✅ Manual de rollback
✅ Backup diario (Supabase)
```

### R-16: Monitoreo

```
✅ Vercel Analytics
✅ Google Analytics
✅ Error reporting (opcional: Sentry)
✅ Uptime monitoring (UptimeRobot free)
```

### R-17: Seguridad

```
✅ GitHub Security Advisories
✅ Dependabot (security updates)
✅ Code review (PRs)
✅ No secrets en repos
```

---

## 9.5 Checklist de Prevención

### Antes de Cada Commit
- [ ] Code review
- [ ] Tests passing
- [ ] No cambios en .env
- [ ] Sin secrets en commit

### Antes de Cada Deploy
- [ ] Staging deployment
- [ ] Testing en staging
- [ ] Backup DB
- [ ] Rollback plan

### Durante Desarrollo
- [ ] Monitorear performance
- [ ] Review seguridad regular
- [ ] Feedback users/conductores
- [ ] Documentar learnings

---

## 9.6 Métricas de Salud del Proyecto

| Métrica | Meta MVP | Alerta |
|--|--|--|
| Time to Interactive | < 3s | < 5s (warning) |
| Error Rate | < 1% | > 5% (investigate) |
| Uptime | > 99% | < 95% (investigate) |
| User Retention (7d) | > 40% | < 20% (investigate) |
| Driver Retention | > 60% | < 40% (investigate) |
| Rating Average | > 4.0 | < 3.5 (investigate) |

---

*Documento versión 1.0 — Generado para MVP Última Milla Local*
