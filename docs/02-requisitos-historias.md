# Requisitos y Historias de Usuario - ProbarRuflo

## 2.1 Requisitos Funcionales Detallados

### 2.1.1 Autenticación y Autorización

| RFQ | Requisito | Criterios de Aceptación |
|-----|-----------|------------------------|
| RFQ-01 | El sistema permite a nuevos usuarios registrarse mediante formulario de email/password y OAuth Google | - Formulario validado (email, longitud pass) <br> - Usuario persistente en BD <br> - Email enviado para confirmación (puede omitirse en MVP v1) <br> - Session JWT válido 30 días |
| RFQ-02 | El sistema permite a usuarios iniciar sesión con credenciales o Google OAuth | - Login exitoso redirige a dashboard <br> - JWT generado con claims apropiados <br> - Refresh token rotativo |
| RFQ-03 | El sistema permite recuperación de contraseña vía email | - Email de reset enviado <br> - Link válido 1 hora <br> - Contraseña generada con min 1 mayúscula, 1 número |

### 2.1.2 Gestión de Perfiles

| RFQ | Requisito | Criterios de Aceptación |
|-----|-----------|------------------------|
| RFQ-04 | El sistema permite a usuarios visualizar y editar su perfil básico | - Nombre, email, teléfono, foto de perfil <br> - Campos validados <br> - Cambios reflejados en < 1s |
| RFQ-05 | El sistema permite a usuarios convertirse en conductor | - Toggle "Quiero ser conductor" <br> - Formulario específico solo visible si activo <br> - Campos: vehículo, experiencia, descripción |
| RFQ-06 | El sistema permite a conductores configurar horarios de disponibilidad | - Bloques horarios (inicio-fin, días) <br> - Mínimo 1 bloque, máximo 8 <br> - Horarios en zona horaria configurada |
| RFQ-07 | El sistema permite a conductores subir documentos requeridos | - Licencia de conducir <br> - Seguro vigente <br> - Registro vehicular <br> - Estado: Pendiente/Revisado/Rechazado |

### 2.1.3 Catálogo de Conductores

| RFQ | Requisito | Criterios de Aceptación |
|-----|-----------|------------------------|
| RFQ-08 | El sistema muestra lista de conductores disponibles | - Filtrado por disponibilidad horaria actual <br> - Tarjeta de conductor con: nombre, vehículo, puntuación, disponibilidad <br> - Caching de disponibilidad (actualizar cada 5 min) |
| RFQ-09 | El sistema muestra ficha detallada de conductor | - Nombre, puntuación (X.XX/5), vehículo (marca/modelo/año) <br> - Horarios de trabajo, descripción del servicio <br> - Botón "Contactar" + datos de contacto |
| RFQ-10 | El sistema muestra historial de valoraciones | - Lista de valoraciones recientes <br> - Puntuación por servicio (1-5) + comentario <br> - Puntuación promedio recalculada en tiempo real |

### 2.1.4 Gestión de Solicitudes

| RFQ | Requisito | Criterios de Aceptación |
|-----|-----------|------------------------|
| RFQ-11 | El sistema permite crear nueva solicitud de traslado | - Campos: origen, destino (text), fecha/hora, tipo (personal/maletas)<br> - Fecha mínima: ahora, máxima: +30 días<br> - Validación de campos |
| RFQ-12 | El sistema filtra conductores disponibles para la solicitud | - Filtrado por: disponibilidad en fecha/hora seleccionada <br> - Mostrar máximo 10 conductores <br> - Ordenamiento por: puntuación descendente > disponibilidad |
| RFQ-13 | El sistema permite asignar conductor a solicitud | - Usuario ve lista filtrada <br> - Selección de conductor <br> - Confirmación con datos de contacto <br> - Estado: "Asignado a [nombre]" |
| RFQ-14 | El sistema gestiona estados de solicitud | - Pendiente → Asignado → Completado/Cancelado <br> - Notificación por email de asignación <br> - Historial de estados en solicitud |

### 2.1.5 Valoraciones

| RFQ | Requisito | Criterios de Aceptación |
|-----|-----------|------------------------|
| RFQ-15 | El sistema permite calificar conductor después del servicio | - Popup obligatorio post-servicio completado <br> - 1-5 estrellas + comentario opcional (max 500 caracteres) <br> - Publicación inmediata |
| RFQ-16 | El sistema calcula y muestra promedio de valoraciones | - Promedio redondeado a 2 decimales <br> - Recalculación con cada nueva valoración <br> - Protección contra spam (1 valoración por servicio) |

---

## 2.2 Requisitos No Funcionales

| RNFQ | Requisito | Justificación |
|------|-----------|---------------|
| RNFQ-01 | Tiempo de carga inicial < 1.5s (mobile) | Mobile-first: usuarios con conexiones variables en zonas de transporte |
| RNFQ-02 | Time to Interactive < 3s | Experiencia responsive incluso con carga moderada |
| RNFQ-03 | API response time < 200ms (endpoints críticos) | Performance consistente en producción |
| RNFQ-04 | Uptime > 99% | Disponibilidad continua para servicio 24/7 |
| RNFQ-05 | HTTPS obligatorio | Seguridad en tránsito de datos |
| RNFQ-06 | Rate limiting: 5 intentos login fallido | Prevención de brute-force |
| RNFQ-07 | Autenticación JWT con bcrypt/argon2 | Seguridad de credenciales |
| RNFQ-08 | Mobile-first responsive | 70% de tráfico móvil esperado |
| RNFQ-09 | Validación de inputs frontend+backend | Defensa en profundidad |
| RNFQ-10 | Backups diarios automáticos | Protección de datos |

---

## 2.3 Historias de Usuario

### Epico 1: Autenticación y Onboarding

| ID | Historia de Usuario | Prioridad | Puntos | Criterios de Aceptación |
|----|---------------------|-----------|--------|------------------------|
| US-01 | Como usuario nuevo, quiero registrarme con mi email para acceder a la plataforma | Alta | 3 | - Formulario completado <br> - Email enviado <br> - Usuario activo |
| US-02 | Como usuario registrado, quiero iniciar sesión para acceder a mis funciones | Alta | 1 | - Login exitoso <br> - Session JWT activo <br> - Redirección a dashboard |
| US-03 | Como usuario, quiero confirmar mi email para asegurar mi cuenta | Media | 2 | - Email de verificación enviado <br> - Cuenta activa tras confirmación |

### Epico 2: Gestión de Perfil y Disponibilidad

| ID | Historia de Usuario | Prioridad | Puntos | Criterios de Aceptación |
|----|---------------------|-----------|--------|------------------------|
| US-04 | Como usuario, quiero completar mi perfil personal (nombre, teléfono, foto) | Alta | 3 | - Datos guardados <br> - Perfil visible en publico |
| US-05 | Como conductor, quiero marcar que estoy disponible para recibir solicitudes | Alta | 2 | - Toggle disponible <br> - Horarios configurados <br> - Aparece en lista filtrada |
| US-06 | Como conductor, quiero configurar mis horarios de trabajo | Alta | 5 | - Bloques horarios guardados <br> - Filtrado por disponibilidad |
| US-07 | Como conductor, quiero subir los documentos requeridos (licencia, seguro) | Media | 3 | - Archivos subidos <br> - Estado: Revisión pendiente |
| US-08 | Como conductor, quiero añadir una descripción de mi servicio | Media | 2 | - Texto guardado <br> - Visible en ficha de conductor |

### Epico 3: Catálogo de Conductores

| ID | Historia de Usuario | Prioridad | Puntos | Criterios de Aceptación |
|----|---------------------|-----------|--------|------------------------|
| US-09 | Como usuario, quiero ver los conductores disponibles ahora mismo | Alta | 3 | - Lista filtrada por horario actual <br> - Tarjetas con info esencial |
| US-10 | Como usuario, quiero ver el perfil detallado de un conductor | Alta | 2 | - Ficha con datos completos <br> - Botón contactar visible |
| US-11 | Como usuario, quiero ver la puntuación y valoraciones de un conductor | Alta | 2 | - Promedio visible <br> - Historial de valoraciones |
| US-12 | Como usuario, quiero filtrar conductores por tipo de vehículo | Media | 3 | - Filtros aplicables <br> - Resultados actualizados |

### Epico 4: Solicitudes de Servicio

| ID | Historia de Usuario | Prioridad | Puntos | Criterios de Aceptación |
|----|---------------------|-----------|--------|------------------------|
| US-13 | Como usuario, quiero crear una solicitud de traslado | Alta | 3 | - Formulario completado <br> - Solicitud guardada <br> - Estado: Pendiente |
| US-14 | Como usuario, quiero ver conductores disponibles para mi solicitud | Alta | 5 | - Filtrado por horario deseado <br> - Lista de conductores disponibles |
| US-15 | Como usuario, quiero seleccionar un conductor para mi solicitud | Alta | 3 | - Selección confirmada <br> - Estado: Asignado <br> - Datos de contacto mostrados |
| US-16 | Como usuario, quiero recibir notificación de asignación | Media | 2 | - Email de asignación <br> - Información del conductor |
| US-17 | Como usuario, quiero contactar a mi conductor asignado | Alta | 2 | - Teléfono/WhatsApp visibles <br> - Botón de llamada |
| US-18 | Como usuario, quiero marcar mi solicitud como completada | Alta | 2 | - Botón "Completar" <br> - Flujo a valoraciones |

### Epico 5: Valoraciones y Reputación

| ID | Historia de Usuario | Prioridad | Puntos | Criterios de Aceptación |
|----|---------------------|-----------|--------|------------------------|
| US-19 | Como usuario, quiero calificar al conductor después del servicio | Alta | 2 | - Popup tras completar <br> - 1-5 estrellas + comentario |
| US-20 | Como usuario, quiero editar mi valoración hasta 24 horas después | Media | 2 | - Edición permitida <br> - Publicación nueva valoración |
| US-21 | Como conductor, quiero ver mi puntuación promedio | Alta | 1 | - Promedio en perfil <br> - Actualización en tiempo real |
| US-22 | Como conductor, quiero ver mis valoraciones recibidas | Alta | 2 | - Lista de valoraciones <br> - Fechas y comentarios |

### Epico 6: Administración (Básico)

| ID | Historia de Usuario | Prioridad | Puntos | Criterios de Aceptación |
|----|---------------------|-----------|--------|------------------------|
| US-23 | Como administrador, quiero ver lista de todos los usuarios y conductores | Media | 3 | - Dashboard con todos usuarios <br> - Filtros por rol |
| US-24 | Como administrador, quiero ver solicitudes en pipeline | Media | 3 | - Lista de solicitudes <br> - Estados y tiempos |
| US-25 | Como administrador, quiero aprobar/rechazar documentos de conductores | Media | 3 | - Revisión de documentos <br> - Aprobación manual o automática |

---

*Documento versión 1.0 — Generado para MVP Última Milla Local*
