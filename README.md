# ProbarRuflo Última Milla Local

> Plataforma digital que conecta usuarios con conductores independientes para traslados de última milla, sin geolocalización, sin tracking GPS, sin procesamiento de pagos integrado.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/)

## 🎯 Visión

Conectar usuarios con conductores independientes para traslados de corta distancia (< 10 km), enfocada en simplicidad, transparencia y economía.

## ✨ Características MVP v1

- ✅ Autenticación (email/password + Google OAuth)
- ✅ Gestión de perfiles (usuarios y conductores)
- ✅ Disponibilidad horaria
- ✅ Catálogo de conductores disponibles
- ✅ Solicitudes de traslados
- ✅ Valoraciones de conductores
- ✅ Contactos directos

## 🛠️ Stack Tecnológico

- **Frontend:** Next.js 14 + Tailwind CSS + shadcn/ui
- **Backend:** Supabase (PostgreSQL + Auth + Storage)
- **Hosting:** Vercel (Edge Functions)
- **Analytics:** Google Analytics 4
- **Emails:** Resend

## 📚 Documentación

Ver carpeta `/docs` para análisis completo:

- [Análisis Funcional](./docs/01-analisis-funcional.md)
- [Requisitos e Historias](./docs/02-requisitos-historias.md)
- [Modelo de Datos](./docs/03-modelo-datos.md)
- [Arquitectura](./docs/04-arquitectura.md)
- [Tech Stack](./docs/05-tech-stack.md)
- [Estructura Proyecto](./docs/06-estructura-proyecto.md)
- [API REST](./docs/07-api-REST.md)
- [Roadmap](./docs/08-roadmap.md)
- [Análisis de Riesgos](./docs/09-riesgos.md)
- [MVP](./docs/10-mvp.md)
- [Guía Rápida](./docs/GUIDA-RAPIDA.md)

## 🚀 Quick Start

```bash
# Instalar dependencias
npm install

# Configurar .env
cp .env.example .env

# Iniciar desarrollo
npm run dev
```

Ver [Guía Rápida](./docs/GUIDA-RAPIDA.md) para configuración completa.

## 📋 Roadmap

### MVP v1 (Actual)
- Autenticación básica
- Gestión de disponibilidad
- Listado conductores
- Crear solicitudes
- Valoraciones simples

### Próximo (v2)
- Integración geocoding (mapas)
- Notificaciones push
- Chat básico (opcional)

### Futuro (v3)
- Integración Stripe (pagos)
- Geolocalización en tiempo real
- Tracking GPS del viaje

## 💰 Costos

- **Desarrollo:** $0-10/mes (free tiers)
- **Hosting:** $0-20/mes (Vercel free tier)
- **Base de datos:** $0-25/mes (Supabase free tier)
- **Dominio:** ~$10/año

**Total:** ~$0-35/mes

## 📝 Licencia

MIT License - Ver archivo [LICENSE](LICENSE)

---

<div align="center">
  <strong>Desarrollado para conectar usuarios con conductores independientes</strong>
</div>
