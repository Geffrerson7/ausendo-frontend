# Ausendo Web

Aplicación web de **Ausendo**, un sistema para gestionar solicitudes de vacaciones y permisos con flujo de aprobación.
El empleado solicita, el jefe de área aprueba o rechaza y RR. HH. administra empleados, áreas y saldos. Funciona en celular, tablet y escritorio.

Proyecto final del Programa de formación en IA para desarrolladores de MyApps.

> Repositorio del backend: `<URL del repo del backend>`
> Aplicación desplegada: `<URL de Vercel>`

## Stack

- **React** + **TypeScript** con **Vite**
- **Tailwind CSS** (diseño responsive, mobile-first)
- **Vitest** + **Testing Library** para los tests
- **GitHub Actions** para correr los tests en cada pull request
- Despliegue en **Vercel**

## Requisitos

- Node.js 20 o superior
- npm
- La API de Ausendo corriendo (local o desplegada)

## Instalación

```bash
git clone <URL de este repositorio>
cd ausendo-web
npm install
cp .env.example .env      # completa VITE_API_URL
npm run dev
```

La aplicación queda disponible en `http://localhost:5173`.

### Variables de entorno

| Variable | Descripción |
|---|---|
| `VITE_API_URL` | URL base de la API, por ejemplo `http://localhost:3000` |

Las variables que empiezan con `VITE_` quedan visibles en el navegador: nunca pongas secretos en ellas. En producción se configuran en Vercel.

## Scripts

| Comando | Para qué sirve |
|---|---|
| `npm run dev` | Levantar en modo desarrollo |
| `npm run test` | Correr los tests |
| `npm run lint` | Revisar el estilo del código |
| `npm run build` | Compilar para producción (incluye la revisión de tipos) |
| `npm run preview` | Probar el build localmente |

## Pantallas por rol

| Rol | Pantallas |
|---|---|
| `EMPLEADO` | Login, dashboard (saldo y solicitudes), nueva solicitud, historial, notificaciones |
| `JEFE` | Todo lo del empleado, bandeja de pendientes de su área y calendario de ausencias del equipo |
| `ADMIN` (RR. HH.) | Empleados, áreas y jefes, saldos y todas las solicitudes con filtros |

## Diseño responsive

Todas las pantallas se diseñan primero para el celular y se revisan en tres anchos antes de cada merge:

| Dispositivo | Ancho |
|---|---|
| Celular | 360 px |
| Tablet | 768 px |
| Escritorio | 1280 px |

- Las tablas se muestran como tarjetas en el celular.
- El calendario de ausencias se ve por mes en escritorio y como lista por fechas en el celular.
- No hay app nativa ni PWA: desde el celular se usa la versión web.

## Relación con la API

- Las reglas de negocio (RN-01 a RN-08) las aplica el backend. El frontend puede validar para dar una mejor experiencia, pero siempre muestra el mensaje de error que devuelve la API.
- Las vacaciones se cuentan en días calendario, incluidos fines de semana y feriados.
- Los endpoints disponibles están documentados en el README del backend.

## Forma de trabajo

### Mini-ODD

Cada funcionalidad tiene una **spec** con criterios de aceptación y se divide en **tasks** de 1 a 2 horas. Todo vive en `odd/tasks/`:

```
odd/tasks/
├── specs/   # una spec por historia de usuario
├── tasks/   # una task por unidad de trabajo, con responsable
└── log/     # qué se hizo y cómo se verificó en cada task
```

Las reglas que siguen los agentes de IA están en [`AGENTS.md`](./AGENTS.md).

### TDD

Cada task sigue el ciclo RED → GREEN → refactor, y cada paso queda en su propio commit:

```
test(AUS-20): request form shows API error (RED)
feat(AUS-20): show API error in request form (GREEN)
```

### Jira, ramas y pull requests

1. Cada task es una subtarea en Jira con su clave (`AUS-20`).
2. Se trabaja en una rama `feature/AUS-20-descripcion-corta`.
3. Se abre un pull request hacia `main` con capturas en celular y escritorio.
4. GitHub Actions corre los tests; si fallan, no se puede hacer merge.
5. Otro integrante revisa (con ayuda de su agente) y aprueba.
6. Merge con **merge commit**, sin squash, para conservar el historial RED/GREEN.

Estados del tablero: Backlog → Listo → En curso → En revisión → Hecho.

## Despliegue

La aplicación se despliega en Vercel desde la rama `main`. `VITE_API_URL` se configura en el panel del proyecto en Vercel con la URL de la API en producción.

## Equipo

| Integrante | Rol | Módulo | Agente de IA |
|---|---|---|---|
| `<Nombre>` | Full stack | Auth, roles, empleados y saldos (panel de RR. HH.) | Claude Code (Claude Pro) |
| `<Nombre>` | Full stack | Solicitudes y flujo de aprobación | Opencode / Codex (ChatGPT Plus) |
| `<Nombre>` | Frontend | Layout, dashboard, calendario y notificaciones | Google Antigravity (Google AI Plus) |

## Declaración de uso de IA

Usamos agentes de IA para planificar, escribir tests, implementar componentes y revisar código. Todas las reglas que siguen están en `AGENTS.md`, y cada interacción relevante (prompt literal, propuesta, decisión y verificación) está registrada en `ai-log.md`.

Ningún cambio se integra sin que una persona lo revise: cada pull request lo aprueba un integrante distinto al autor, después de correr los tests, leer el diff y revisar la pantalla en celular y escritorio.

| Integrante | Herramienta y modelo | Qué hizo la IA | Qué hicimos nosotros |
|---|---|---|---|
| `<Nombre>` | Claude Code – `<modelo>` | `<completar al final>` | `<completar al final>` |
| `<Nombre>` | Opencode / Codex – `<modelo>` | `<completar al final>` | `<completar al final>` |
| `<Nombre>` | Google Antigravity – `<modelo>` | `<completar al final>` | `<completar al final>` |