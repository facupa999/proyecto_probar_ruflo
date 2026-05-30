# Análisis Funcional - Proyecto ProbarRuflo: Última Milla Local

## 1. Contexto y Problema

### 1.1 Visión del Producto
Una plataforma digital que conecta usuarios con conductores independientes para traslados de corta distancia (última milla), eliminando barreras de entrada de servicios tipo Uber y enfocándose en la simplicidad, transparencia y economía.

### 1.2 Alcance del MVP (Última Milla Local)
- **Tipo de traslados**: Corta distancia (menos de 10 km)
- **Ámbito geográfico**: Barrios o distritos específicos dentro de una ciudad
- **Funcionalidad central**: Matching usuario ↔ conductor basado en horarios
- **Limitaciones intencionales**:
  - Sin geolocalización en tiempo real
  - Sin seguimiento GPS
  - Sin procesamiento de pagos integrado (contacto directo para pago)

## 2. Requisitos Funcionales

### 2.1 Módulo de Autenticación y Perfiles

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| AF-01 | Registro de Usuarios | Formulario con nombre, email, contraseña, teléfono | Alta |
| AF-02 | Inicio de sesión | Login con email/contraseña + Google OAuth | Alta |
| AF-03 | Recuperación de contraseña | Flow de reset vía email | Media |
| AF-04 | Perfil de Usuario | Visualizar/editar datos personales | Alta |
| AF-05 | Perfil de Conductor | Subir disponibilidad horaria, descripción del vehículo, documentación requerida | Alta |
| AF-06 | Estado del Conductor | Toggle: Disponible/No disponible + Horario de trabajo | Alta |

### 2.2 Módulo de Gestión de Conductores

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| AF-07 | Lista de Conductores | Mostrar conductores disponibles filtrado por horario actual | Alta |
| AF-08 | Ficha de Conductor | Nombre, puntuación, vehículo, horarios, mensaje | Alta |
| AF-09 | Historial de Valoraciones | Lista de valoraciones recientes con puntuación promedio | Media |
| AF-10 | Gestión de Horarios | CRUD de bloques de disponibilidad | Alta |
| AF-11 | Validación de Documentos | Estado de revisión de licencia, seguro, vehículo | Media |

### 2.3 Módulo de Solicitud de Servicio

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| AF-12 | Crear Solicitud | Origen, destino, fecha/hora deseada, tipo de traslado | Alta |
| AF-13 | Matching de Conductores | Filtrar conductores disponibles en ese horario | Alta |
| AF-14 | Asignación | Usuario selecciona conductor de la lista filtrada | Alta |
| AF-15 | Confirmación | Notificación de asignación + datos de contacto | Alta |
| AF-16 | Estado de Solicitud | Pendiente/Confirmado/Completado/Cancelado | Media |

### 2.4 Módulo de Valoraciones

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| AF-17 | Calificar Conductor | 1-5 estrellas + comentario opcional | Alta |
| AF-18 | Publicar Valoración | Mostrar en perfil del conductor con fecha | Alta |
| AF-19 | Promedio de Puntuación | Cálculo automático en tiempo real | Alta |
| AF-20 | Historial de Valoraciones | Listar todas las valoraciones recibidas | Media |

## 3. Requisitos No Funcionales

### 3.1 Desempeño
- NRO-01: Time to Interactive < 3 segundos en móviles
- NRO-02: Tiempo de respuesta de API < 200ms para endpoints críticos
- NRO-03: Carga de primera visualización < 1.5 segundos

### 3.2 Seguridad
- NRO-04: Autenticación con bcrypt/argon2
- NRO-05: Validación de inputs en todos los endpoints
- NRO-06: Rate limiting en endpoints de autenticación (5 intentos)
- NRO-07: HTTPS obligatorio en producción

### 3.3 Usabilidad
- NRO-08: Diseño responsive (Mobile-first)
- NRO-09: Interfaz clara con navegación simplificada
- NRO-10: Onboarding < 3 pasos para registrarse

### 3.4 Confiabilidad
- NRO-11: Uptime > 99% en producción
- NRO-12: Backups diarios automáticos
- NRO-13: Rate limiting para evitar abuss

### 3.5 Compatibilidad
- NRO-14: Soporte para iOS Safari, Android Chrome, Desktop browsers
- NRO-15: Compatibilidad con iOS 15+, Android 10+

## 4. Flujos de Usuario Principales

### 4.1 Flujo de Registro e Inicio de Sesión
```
1. Usuario visita app
2. Click en "Registrarse"
3. Completa formulario (nombre, email, pass, teléfono)
4. Recibe email de verificación (opcional para MVP)
5. Puede iniciar sesión inmediatamente
```

### 4.2 Flujo de Conductor (Registro y Disponibilidad)
```
1. Usuario selecciona "Quiero ser conductor"
2. Completa perfil conductor (vehículo, experiencia)
3. Carga documentación (licencia, seguro, vehículo)
4. Define horarios de disponibilidad
5. Toggle "Disponible" cuando está trabajando
6. Usuario visualiza lista de conductores disponibles
```

### 4.3 Flujo de Solicitud de Servicio
```
1. Usuario ingresa origen y destino
2. Selecciona fecha/hora
3. App filtra conductores disponibles en ese horario
4. Usuario ve lista con puntuaciones y vehículos
5. Usuario selecciona conductor
6. App muestra datos de contacto
7. Usuario realiza pago directo (método acordado)
8. Usuario califica después del servicio
```

### 4.4 Flujo de Valoración
```
1. Después de cada servicio completado
2. Usuario ve popup para calificar (1-5 estrellas)
3. Opcional: comentario de texto
4. Publicar valoración
5. Conductor ve actualización de puntuación promedio
```

## 5. Métricas de Éxito (KPIs)

- **M-01**: Tiempo promedio para completar un pedido (< 2 min)
- **M-02**: Tasa de conversión registro → usuario activo (> 40%)
- **M-03**: Porcentaje de conductores respondiendo (< 15 min)
- **M-04**: Puntuación promedio del sistema (meta: > 4.5)
- **M-05**: Retención de usuarios semanales (> 60%)

## 6. Definiciones de Negocio

| Término | Definición |
|---------|-------------|
| **Última milla** | Traslado de menos de 10 km entre dos puntos dentro del mismo distrito/barrio |
| **Conductor disponible** | Conductor con toggle activado y dentro de sus horarios configurados |
| **Valoración** | Calificación 1-5 estrellas + comentario (puede editar hasta 24h) |
| **Disponibilidad** | Bloque de tiempo configurado por conductor cuando acepta trabajar |

---

*Documento versión 1.0 — Generado para MVP Última Milla Local*
