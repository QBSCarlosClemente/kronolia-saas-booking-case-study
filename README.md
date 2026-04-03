# 📅 Kronolia — Plataforma SaaS de Reservas

> **Case Study** · Documentación de arquitectura, decisiones técnicas y lecciones aprendidas. No contiene código fuente por razones de confidencialidad.

![Status](https://img.shields.io/badge/Status-En_Producción-brightgreen)
![Industry](https://img.shields.io/badge/Industry-SaaS_·_Healthcare_·_Servicios-blue)
![Stack](https://img.shields.io/badge/Stack-Next.js_14_·_TypeScript_·_PostgreSQL-orange)

---

## El Problema

Profesionales independientes — médicos, dentistas, psicólogos, terapeutas, estéticas — gestionan sus citas de forma manual vía WhatsApp o teléfono. Esto genera:

- **Doble-booking** y errores frecuentes por gestión manual de agendas
- **Alto índice de ausencias** por falta de recordatorios automatizados
- **Pérdida de clientes** que no pueden reservar fuera del horario de atención
- **Tiempo profesional desperdiciado** en tareas administrativas repetitivas

## La Solución

Sistema SaaS multi-tenant que automatiza reservas 24/7, sincroniza con Google Calendar y envía recordatorios vía WhatsApp Business.

### Alcance
- **24 pantallas** · **4 módulos** · Web responsive + Portal público de reservas

---

## Arquitectura

```
┌──────────────────────────────────────────────────────────────┐
│                    FRONTEND (Next.js 14 + SSR)               │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐ │
│  │Portal Público│  │   Portal     │  │      Admin         │ │
│  │  /dr-garcia  │  │ Profesional  │  │   (Multi-tenant)   │ │
│  │  (Reservas)  │  │  (Gestión)   │  │   (Plataforma)     │ │
│  └──────┬───────┘  └──────┬───────┘  └────────┬───────────┘ │
└─────────┼─────────────────┼───────────────────┼─────────────┘
          │                 │                   │
┌─────────▼─────────────────▼───────────────────▼─────────────┐
│                      API REST (Node.js)                      │
│  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌─────────────────┐ │
│  │Bookings │ │ Calendar │ │ WhatsApp │ │    Payments      │ │
│  │ Engine  │ │  Sync    │ │ Notify   │ │  (Mercado Pago)  │ │
│  └────┬────┘ └────┬─────┘ └────┬─────┘ └───────┬─────────┘ │
└───────┼───────────┼────────────┼────────────────┼───────────┘
        │      ┌────▼─────┐ ┌───▼──────┐   ┌─────▼──────┐
        │      │  Google  │ │  Twilio  │   │  Mercado   │
        │      │ Calendar │ │ WhatsApp │   │   Pago     │
        │      │   API    │ │ Business │   │   API      │
        │      └──────────┘ └──────────┘   └────────────┘
┌───────▼─────────────────────────────────────────────────────┐
│       PostgreSQL (Prisma ORM) + Redis Cache                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ Tenants  │ │Bookings  │ │ Services │ │Payments  │       │
│  │ (Orgs)   │ │(Citas)   │ │(Catálogo)│ │(Cobros)  │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
└─────────────────────────────────────────────────────────────┘
```

### Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Frontend | Next.js 14 + TypeScript + Tailwind CSS |
| ORM | Prisma |
| Base de datos | PostgreSQL |
| Cache | Redis |
| Mensajería | Twilio (WhatsApp Business API) |
| Calendar | Google Calendar API (OAuth 2.0) |
| Pagos | Mercado Pago (señas y suscripciones) |
| Deploy | Docker + Turborepo |

---

## Decisiones Arquitectónicas Clave

### 1. Multi-tenancy con Row-Level Security

**Problema:** Miles de profesionales independientes usando la misma plataforma, cada uno con sus datos aislados.

**Decisión:** Multi-tenancy a nivel de base de datos con `tenant_id` en cada tabla y Row-Level Security en PostgreSQL. Prisma middleware inyecta el tenant automáticamente en cada query.

**Trade-off:** Mayor complejidad en queries vs. costo de infraestructura de una BD por tenant. A esta escala, shared DB con RLS es la opción correcta.

### 2. SSR para SEO en Portales Públicos

**Problema:** Cada profesional tiene su URL pública (`plataforma.com/dr-garcia`) que necesita ser indexable por Google.

**Decisión:** Next.js 14 con Server-Side Rendering para las páginas públicas. Las páginas del panel administrativo usan Client-Side Rendering.

**Resultado:** Los profesionales aparecen en búsquedas de Google como "dentista en Monterrey" sin esfuerzo adicional.

### 3. Sincronización Bidireccional con Google Calendar

**Problema:** Los profesionales ya usan Google Calendar. No van a abandonar su herramienta por otra.

**Decisión:** Sincronización bidireccional vía webhooks. Las citas de Kronolia aparecen en el Google Calendar del profesional, y los eventos externos del calendario bloquean automáticamente la disponibilidad en Kronolia.

**Complejidad:** Manejo de conflictos de concurrencia, zonas horarias, y eventos recurrentes.

### 4. Reserva Sin Registro + Seña Opcional

**Problema:** Cada paso de fricción en el proceso de reserva pierde clientes.

**Decisión:** Los clientes pueden reservar en 60 segundos sin crear cuenta. Solo nombre, teléfono y selección de horario. Opcionalmente, el profesional puede configurar cobro de seña vía Mercado Pago para reducir no-shows.

---

## Diseño UX/UI

### Filosofía de Diseño
- **Zero fricción** — reserva completa en 60 segundos
- **Mobile-first** — 80% del tráfico viene de celulares
- **Sin registro** para reservar
- **Responsive** · **SSR** · **WCAG 2.1** · **SEO Ready**

### Módulos
```
Portal Público:  Selección de servicio → Calendario → Datos → Confirmación
Panel Profesional: Dashboard → Calendario → Citas → Servicios → Horarios → Clientes
Panel Admin:     Dashboard → Profesionales → Planes → Configuración
```

---

## Impacto de Negocio

| Métrica | Resultado |
|---------|-----------|
| Disponibilidad | Reservas 24/7 sin intervención del profesional |
| No-shows | Reducción significativa con recordatorios WhatsApp |
| Tiempo admin | Cero gestión manual de mensajes y agenda |
| Imagen | Página pública propia + confirmaciones automáticas |

### Modelo de Negocio
- Suscripciones mensuales recurrentes (Básico / Profesional)
- Comisión por pagos de señas procesadas
- Bajo costo de adquisición (referidos entre colegas)
- Data de comportamiento para upselling

---

## Lecciones Aprendidas

1. **WhatsApp > Email para recordatorios en LATAM**: La tasa de apertura de WhatsApp es 5x mayor que email. Los recordatorios 24h y 2h antes redujeron no-shows dramáticamente.

2. **El onboarding del profesional es el cuello de botella**: No importa qué tan bueno sea el producto si el profesional no completa su configuración. Invertí en un wizard guiado que configura servicios, horarios y conecta Google Calendar en menos de 10 minutos.

3. **Mercado Pago > Stripe para LATAM**: Para el mercado mexicano y latinoamericano, Mercado Pago tiene mejor penetración, menores comisiones y soporte para OXXO pay.

---

## Autor

**Carlos Clemente Olivares**
Senior Software Engineer | IT/OT Integration Specialist

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Carlos_Clemente-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/carlosclemente-qbs/)
[![Email](https://img.shields.io/badge/Email-carlos.clemente@qbsoft.com.mx-D14836?style=flat&logo=gmail)](mailto:carlos.clemente@qbsoft.com.mx)
