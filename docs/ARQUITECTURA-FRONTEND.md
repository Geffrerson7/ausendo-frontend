# Arquitectura del frontend – Ausendo Web

Este documento explica qué arquitectura elegimos para el frontend, por qué la elegimos, qué alternativas descartamos y cómo puede evolucionar.

## 1. Contexto

| Factor | Situación |
|---|---|
| Producto | Gestión de vacaciones y permisos con aprobación (Ausendo) |
| Stack definido por el curso | React, TypeScript, despliegue en Vercel |
| Backend | API REST en NestJS, en un repositorio aparte. Aplica todas las reglas de negocio. |
| Usuarios | Empleados, jefes y RR. HH. de pymes, muchos desde el celular |
| Requisito clave | Responsive en todas las pantallas (celular, tablet y escritorio), sin app nativa |
| Equipo y plazo | 1 frontend principal (los full stack también hacen sus pantallas), 2 semanas, defensa oral sin IA |

## 2. Decisión

**SPA (Single Page Application) en React + TypeScript con Vite, Tailwind CSS (mobile-first), React Router y una organización por funcionalidades (*feature-based*).**

La estructura de carpetas sigue la recomendación de [Recommended Folder Structure for React 2025](https://dev.to/pramod_boda/recommended-folder-structure-for-react-2025-48mc), adaptada a TypeScript (todo en `.ts` / `.tsx`) y a Tailwind (sin CSS por componente ni carpeta de estado global).

```
Navegador
┌──────────────────────────── Ausendo Web (SPA) ────────────────────────────┐
│                                                                            │
│  routes/      Qué pantalla se ve en cada URL y quién puede verla (rol)     │
│     │                                                                      │
│     ▼                                                                      │
│  pages/       Pantallas delgadas: arman la vista con piezas de features/   │
│     │                                                                      │
│     ▼                                                                      │
│  features/    Lógica por dominio: componentes, hooks y servicios propios   │
│     │         (auth, requests, approvals, calendar, admin, notifications)  │
│     ▼                                                                      │
│  services/api.ts   Cliente único: URL base, token JWT, errores 401/403/422 │
│                                                                            │
│  components/  UI reutilizable (common/) y estructura (layout/)             │
│  context/  hooks/  types/  utils/  config/   piezas compartidas            │
└────────────────────────────────────────────────────────────────────────────┘
        │  HTTP + JWT
        ▼
   Ausendo API (NestJS)
```

### Estructura de carpetas

```
ausendo-web/
├── public/                          # archivos estáticos (favicon)
├── src/
│   ├── assets/                      # imágenes, íconos, logo
│   ├── components/                  # UI reutilizable, sin lógica de negocio
│   │   ├── common/                  # Button, Input, Modal, StatusBadge, DataTable, EmptyState
│   │   │   └── Button/
│   │   │       ├── Button.tsx
│   │   │       ├── Button.test.tsx
│   │   │       └── index.ts
│   │   └── layout/                  # AppLayout, Sidebar (escritorio), BottomNav (celular)
│   ├── features/                    # un módulo por dominio de negocio
│   │   ├── auth/                    # LoginForm, useLogin, authService
│   │   ├── dashboard/               # BalanceCard, RecentRequests
│   │   ├── requests/                # RequestForm, RequestList, requestsService
│   │   ├── approvals/               # PendingInbox, RejectModal (jefe)
│   │   ├── calendar/                # TeamCalendar (mes) y AbsenceList (celular)
│   │   ├── admin/                   # empleados, áreas, jefes y saldos (RR. HH.)
│   │   └── notifications/           # NotificationList, useNotifications
│   │       ├── components/
│   │       ├── hooks/
│   │       ├── services/            # llamadas a la API de este dominio
│   │       └── index.ts             # lo único que se importa desde fuera
│   ├── pages/                       # una por ruta: DashboardPage, NewRequestPage, AdminPage, NotFoundPage...
│   ├── routes/
│   │   ├── AppRoutes.tsx            # definición de rutas
│   │   └── ProtectedRoute.tsx       # exige sesión y, si se indica, un rol
│   ├── hooks/                       # hooks compartidos: useAuth, useDebounce
│   ├── context/
│   │   └── AuthContext.tsx          # usuario, rol y token de la sesión
│   ├── services/
│   │   └── api.ts                   # cliente HTTP único
│   ├── types/                       # api.types.ts, request.types.ts, user.types.ts
│   ├── utils/                       # dates.ts, constants.ts, validators.ts
│   ├── config/
│   │   └── env.ts                   # lee y valida VITE_API_URL
│   ├── styles/
│   │   └── globals.css              # directivas de Tailwind y estilos base
│   ├── App.tsx
│   └── main.tsx                     # punto de entrada (Vite)
├── tests/                           # tests de integración entre varias features (opcional)
├── odd/tasks/                       # specs, tasks y log del mini-ODD
├── docs/                            # este documento
├── .env.example                     # nombres de variables, sin valores reales
├── AGENTS.md
└── README.md
```

Los tests unitarios (`*.test.tsx`) van junto al componente que prueban. El archivo `.env` existe solo en local y está en `.gitignore`.

### Qué va en cada carpeta

| Carpeta | Responsabilidad | Ejemplo en Ausendo |
|---|---|---|
| `routes/` | Mapa de URLs y protección por rol (solo experiencia de usuario; la seguridad real está en el backend) | `/aprobaciones` solo para `JEFE` |
| `pages/` | Pantalla de una ruta. Delgada: compone piezas de `features/` y `components/layout/` | `NewRequestPage` usa `RequestForm` y `BalanceCard` |
| `features/` | Todo lo de un dominio: sus componentes, hooks y servicios | `features/requests/` |
| `components/common/` | UI genérica y reutilizable, sin conocer el negocio | `StatusBadge`, `Modal`, `DataTable` |
| `components/layout/` | Estructura de la app según el tamaño de pantalla | `Sidebar` en escritorio, `BottomNav` en celular |
| `services/api.ts` | Único lugar que hace `fetch`: URL base, token y errores | Un `401` redirige al login |
| `context/` | Estado compartido mínimo | `AuthContext` |
| `hooks/` | Hooks usados por varias features | `useAuth()` |
| `types/` | Tipos compartidos, sobre todo los de la API | `LeaveRequest`, `RequestStatus`, `Role` |
| `utils/` | Funciones puras, fáciles de testear | `formatDate()`, `countCalendarDays()` |
| `config/` | Configuración por entorno | `env.apiUrl` |

### Reglas de la estructura

1. **Las features se comunican por su `index.ts`.** Desde fuera solo se importa lo que la feature exporta ahí, nunca sus archivos internos.
2. **Una feature no importa de otra feature.** Si dos features necesitan lo mismo, se mueve a `components/common/`, `hooks/`, `types/` o `utils/`.
3. **Solo `services/api.ts` hace `fetch`.** Los servicios de cada feature lo usan; los componentes nunca llaman a la API directamente.
4. **Las páginas no tienen lógica de negocio**: solo componen.
5. **`components/common/` no conoce el negocio**: recibe todo por props.
6. **Tipos estrictos**: nada de `any`; los tipos de la API viven en `types/`.

## 3. Por qué esta arquitectura

| Razón | Explicación |
|---|---|
| **Organización por funcionalidad** | `features/` agrupa el código por dominio, cada uno con sus propios componentes, hooks y servicios, y es la forma principal de escalar que propone la referencia. Cuando se trabaja en "solicitudes", todo está en una carpeta. |
| **Encaja con el equipo** | Cada feature coincide con un módulo del backend y tiene un dueño: `requests` y `approvals` (Full stack 1), `auth` y `admin` (Full stack 2), `dashboard`, `calendar` y `notifications` (Frontend). Menos conflictos de merge. |
| **SPA + API separada** | El backend ya es una API REST. Una SPA la consume directamente y se despliega en Vercel como sitio estático. |
| **Vite** | Arranque y recarga muy rápidos, configuración mínima y Vitest integrado. |
| **Tailwind mobile-first** | El responsive es obligatorio. Con `sm:`, `md:` y `lg:` se resuelve en el mismo componente, sin archivos CSS por componente. |
| **Cliente único de API** | Un solo lugar agrega el token, toma la URL de `VITE_API_URL` y maneja los errores. Si la API cambia, se corrige en un solo sitio, y en los tests se reemplaza fácilmente. |
| **Estado simple** | Estado local con `useState` y `AuthContext` solo para la sesión. Las pantallas cargan datos y muestran formularios; no hace falta una librería de estado global. |
| **Testeable** | Vitest + Testing Library prueban los componentes como los usa la persona, y los servicios de cada feature se simulan sin backend. |
| **Se puede explicar** | Ruta → página → feature → servicio → API es fácil de explicar y modificar en la defensa oral. |

## 4. Diferencias con la estructura de referencia

| En la referencia | En Ausendo | Por qué |
|---|---|---|
| Archivos `.jsx` / `.js` y una carpeta `types/` "si usas TS" | Todo en `.ts` / `.tsx` con TypeScript estricto | El curso exige TypeScript |
| CSS por componente (`Button.module.css`) y `styles/theme.js` | Tailwind en las clases; solo `styles/globals.css` | Responsive mobile-first en el mismo componente |
| `store/` y slices de Redux o Zustand por feature | No se usa | El estado es simple; se puede agregar si crece (sección 7) |
| `context/` con tema y autenticación | Solo `AuthContext` | No hay modo oscuro en el MVP |
| Servicios globales por recurso (`userService.js`) | `services/api.ts` global + servicios dentro de cada feature | Cada servicio vive junto al dominio que lo usa |
| `routes/` con `AppRoutes` y `ProtectedRoute` | Igual, y `ProtectedRoute` también valida el rol | Ausendo tiene tres roles |

## 5. Alternativas consideradas

| Alternativa | Por qué la descartamos |
|---|---|
| **Next.js (renderizado en servidor)** | Su fuerte es el SEO y el renderizado en el servidor, que Ausendo no necesita: es una aplicación interna detrás de un login. Además duplicaría responsabilidades con NestJS. |
| **Estructura plana por tipo técnico** (todos los componentes juntos, todos los hooks juntos) | Funciona en apps pequeñas, pero dispersa el código de una misma funcionalidad y genera más conflictos entre los tres integrantes. |
| **App móvil nativa o PWA** | Fuera del alcance del MVP. Una web responsive cubre el uso desde el celular con un solo código. |
| **Material UI u otra librería de componentes** | Acelera al inicio, pero pesa más, es más difícil de personalizar y agrega una dependencia que aprender. Tailwind da más control sobre el responsive. |
| **Redux o Zustand** | Agregan conceptos y código para un estado que hoy es simple. |
| **Monorepo con el backend** | Habríamos podido compartir tipos, pero decidimos dos repositorios para que cada uno tenga su CI y su despliegue independientes. |

## 6. Consecuencias

**A favor**
- Código de cada dominio en un solo lugar, con un dueño claro.
- Responsive consistente gracias a `components/layout/` y Tailwind.
- Cambios en la API concentrados en `services/` y `types/`.
- Tests rápidos y sin backend.

**En contra (y cómo lo manejamos)**
- **Más carpetas que una estructura plana.** Es el costo de escalar ordenado; la estructura es la misma en todas las features, así que se aprende una vez.
- **Tentación de importar entre features.** Lo evitamos con las reglas de la sección 2 y la revisión de cada PR.
- **Los tipos de la API se duplican** entre backend y frontend. Los mantenemos en `types/` y los revisamos cuando cambia el contrato de la API.
- **Riesgo de errores con fechas por zona horaria** (Lima, UTC-5). Tratamos las fechas de la API como texto `YYYY-MM-DD` y usamos un único helper en `utils/dates.ts`.
- **Las variables `VITE_` son públicas.** Solo guardamos `VITE_API_URL`; ningún secreto vive en el frontend.

## 7. Evolución futura

```
Hoy: SPA feature-based con estado simple
  → + caché y sincronización de datos del servidor (ej. TanStack Query) dentro de cada feature
  → + carga diferida por ruta (lazy) para reducir la primera carga
  → + store/ global si aparece estado compartido complejo
  → + PWA instalable (ícono en el celular, notificaciones push)
  → + tipos generados automáticamente desde la API (OpenAPI)
```

## 8. Resumen para la defensa

> Elegimos una **SPA en React con TypeScript, Vite y Tailwind CSS, organizada por funcionalidades**. Cada feature (solicitudes, aprobaciones, calendario, administración) agrupa sus componentes, hooks y servicios, igual que los módulos del backend, y tiene un dueño en el equipo. Todas las llamadas pasan por un único cliente de API, las páginas solo componen y Tailwind nos permite cumplir el diseño responsive con un enfoque mobile-first. Descartamos Next.js, librerías de componentes pesadas y estado global porque agregaban complejidad sin beneficio para este alcance.
