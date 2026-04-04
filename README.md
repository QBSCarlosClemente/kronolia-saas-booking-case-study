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

```mermaid
graph TB
    subgraph "🌐 Frontend — Next.js 14 SSR"
        PUBLIC["Portal Público<br/>/dr-garcia<br/>(SSR + SEO)"]
        PROF["Portal<br/>Profesional<br/>(Gestión)"]
        ADMIN["Admin<br/>Multi-tenant<br/>(Plataforma)"]
    end

    subgraph "⚡ API REST — Node.js"
        BOOK["Bookings<br/>Engine"]
        CAL["Calendar<br/>Sync"]
        WA["WhatsApp<br/>Notify"]
        PAY["Payments<br/>Mercado Pago"]
    end

    subgraph "🔗 Servicios Externos"
        GCAL["Google<br/>Calendar API"]
        TWILIO["Twilio<br/>WhatsApp"]
        MP["Mercado<br/>Pago API"]
    end

    subgraph "💾 Datos"
        PG[("PostgreSQL<br/>+ RLS")]
        REDIS[("Redis<br/>Cache")]
    end

    PUBLIC --> BOOK
    PROF --> BOOK
    PROF --> CAL
    ADMIN --> PAY

    BOOK --> PG
    BOOK --> REDIS
    CAL <-->|Bidireccional| GCAL
    WA --> TWILIO
    PAY --> MP

    BOOK -.->|Evento: Cita creada| WA

    style PUBLIC fill:#1e3a5f,stroke:#3b82f6,color:#f1f5f9
    style PROF fill:#1e3a5f,stroke:#3b82f6,color:#f1f5f9
    style ADMIN fill:#1e3a5f,stroke:#3b82f6,color:#f1f5f9
    style BOOK fill:#334155,stroke:#22c55e,color:#f1f5f9
    style CAL fill:#334155,stroke:#22c55e,color:#f1f5f9
    style WA fill:#334155,stroke:#22c55e,color:#f1f5f9
    style PAY fill:#334155,stroke:#22c55e,color:#f1f5f9
    style PG fill:#44403c,stroke:#f97316,color:#f1f5f9
    style REDIS fill:#44403c,stroke:#f97316,color:#f1f5f9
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

```mermaid
sequenceDiagram
    participant K as 📅 Kronolia
    participant G as 📆 Google Calendar
    participant W as 💬 WhatsApp

    Note over K,G: Flujo 1: Cita creada en Kronolia
    K->>G: Crear evento en calendario
    K->>W: Recordatorio 24h antes
    K->>W: Recordatorio 2h antes

    Note over K,G: Flujo 2: Evento creado en Google
    G->>K: Webhook: nuevo evento
    K->>K: Bloquear disponibilidad

    Note over K,G: Flujo 3: Paciente responde WhatsApp
    W->>K: "CANCELAR"
    K->>G: Eliminar evento
    K->>K: Liberar horario
```

**Complejidad:** Manejo de conflictos de concurrencia, zonas horarias, y eventos recurrentes.

### 4. Reserva Sin Registro + Seña Opcional

```mermaid
graph LR
    A["👤 Cliente<br/>selecciona servicio"] --> B["📅 Elige<br/>horario"]
    B --> C["📝 Nombre<br/>+ Teléfono"]
    C --> D{Seña<br/>requerida?}
    D -->|No| E["✅ Reserva<br/>confirmada"]
    D -->|Sí| F["💳 Pago<br/>Mercado Pago"]
    F --> E
    E --> G["💬 WhatsApp<br/>confirmación"]

    style A fill:#1e293b,stroke:#3b82f6,color:#f1f5f9
    style B fill:#1e293b,stroke:#3b82f6,color:#f1f5f9
    style C fill:#1e293b,stroke:#3b82f6,color:#f1f5f9
    style E fill:#22c55e,stroke:#16a34a,color:#fff
    style F fill:#334155,stroke:#eab308,color:#f1f5f9
    style G fill:#334155,stroke:#22c55e,color:#f1f5f9
```

---

## Diseño UX/UI

### Filosofía de Diseño
- **Zero fricción** — reserva completa en 60 segundos
- **Mobile-first** — 80% del tráfico viene de celulares
- **Sin registro** para reservar
- **Responsive** · **SSR** · **WCAG 2.1** · **SEO Ready**

---

## Impacto de Negocio

| Métrica | Resultado |
|---------|-----------|
| Disponibilidad | Reservas 24/7 sin intervención del profesional |
| No-shows | Reducción significativa con recordatorios WhatsApp |
| Tiempo admin | Cero gestión manual de mensajes y agenda |
| Imagen | Página pública propia + confirmaciones automáticas |

---

## Lecciones Aprendidas

1. **WhatsApp > Email para recordatorios en LATAM**: La tasa de apertura de WhatsApp es 5x mayor que email. Los recordatorios 24h y 2h antes redujeron no-shows dramáticamente.

2. **El onboarding del profesional es el cuello de botella**: Invertí en un wizard guiado que configura servicios, horarios y conecta Google Calendar en menos de 10 minutos.

3. **Mercado Pago > Stripe para LATAM**: Para el mercado mexicano y latinoamericano, Mercado Pago tiene mejor penetración, menores comisiones y soporte para OXXO pay.

---

## Autor

**Carlos Clemente Olivares**
Senior Software Engineer | IT/OT Integration Specialist

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Carlos_Clemente-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/carlosclemente-qbs/)
