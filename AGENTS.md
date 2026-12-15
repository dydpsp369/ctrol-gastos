# AGENTS.md — Instrucciones globales del repositorio

## 1. Propósito y estado actual

Este repositorio contiene el sistema **Control de gastos** y su arquitectura de agentes para OpenCode.

En el estado actual del repositorio solo existe la arquitectura de agentes y su documentación de configuración. Todavía **no hay código de aplicación, ni frontend existente, ni una selección de framework o biblioteca visual registrada**. Cualquier agente debe verificar el estado real del repositorio antes de asumir lo contrario y no debe inventar resultados de pruebas ni funcionalidades inexistentes.

## 2. Stack general

- **Frontend:** React, Vite, TypeScript y una biblioteca o framework de componentes visuales **seleccionable (no fija)**.
- **Backend:** Python, FastAPI.
- **Base de datos:** MariaDB.
- **ORM y migraciones:** SQLAlchemy, Alembic.
- **Control de versiones y colaboración:** GitHub.

React, Vite y TypeScript siguen siendo la base del frontend. La selección tecnológica afecta únicamente a la biblioteca o framework de interfaz visual, no a la arquitectura general del sistema.

## 3. Regla obligatoria de selección tecnológica frontend

Antes de cualquier tarea frontend, todos los agentes deben consultar `docs/frontend-decisions.md`.

- **Frontend nuevo sin decisión registrada:** el agente `frontend` (o el `coordinador` delegándole la consulta) debe preguntar primero, de forma conversacional y antes de implementar nada:

  ¿Qué framework o biblioteca de componentes visuales querés utilizar en este sistema?

  Opciones sugeridas:

  1. Mantine (opción predeterminada y recomendada)
  2. Material UI
  3. Ant Design
  4. Chakra UI
  5. Tailwind CSS
  6. Otra (indicada por el usuario)

- **Mantine nunca se impone:** solo se recomienda si el usuario no tiene preferencia. La elección siempre es del usuario.
- **No implementar UI ni instalar dependencias** de frontend antes de obtener la respuesta del usuario.
- **Proyecto con frontend existente:** detectar la tecnología visual en `package.json` y las dependencias instaladas, informar al usuario cuál es la tecnología existente y preguntar si desea conservarla o cambiarla.
- **Decisión ya registrada y vigente:** no volver a preguntar en cada interacción, salvo que el usuario solicite cambiarla.
- **Cambio de framework o biblioteca:** analizar las consecuencias y preparar un plan de migración antes de modificar dependencias o componentes.

## 4. Agentes

| ID | Modo | Ruta | Responsabilidad |
| --- | --- | --- | --- |
| `coordinador` | `primary` | `.opencode/agents/coordinador.md` | Coordina el trabajo: analiza pedidos, inspecciona el repositorio, planifica, delega en especialistas, verifica resultados y presenta informes. |
| `frontend` | `all` | `.opencode/agents/frontend.md` | Interfaz de usuario: ejecuta la selección tecnológica, implementa el frontend y registra la decisión. |
| `backend` | `subagent` | `.opencode/agents/backend.md` | Backend con Python, FastAPI, SQLAlchemy y Alembic: APIs REST, lógica de negocio, validación, modelos ORM y migraciones coordinadas. |
| `database` | `subagent` | `.opencode/agents/database.md` | MariaDB: esquema, integridad, consultas SQL, índices, rendimiento, respaldos y migraciones de datos. |
| `qa` | `subagent` | `.opencode/agents/qa.md` | Pruebas y validación: planes de prueba, pruebas automatizadas, criterios de aceptación, regresiones y reporte de defectos. |

- Todos los agentes **heredan el modelo de la sesión**; no tienen asignaciones de modelo propias en `opencode.jsonc` ni en su frontmatter.
- El `coordinador` delega según la especialidad de cada agente y es el agente principal por defecto (`default_agent`).

## 5. Skills disponibles

- **`frontend-framework-selection`** — `.opencode/skills/frontend-framework-selection/SKILL.md`
  - Obligatoria antes de cualquier tarea frontend.
  - Contiene el procedimiento para detectar proyectos nuevos y existentes, consultar preferencias, recomendar tecnologías, verificar documentación oficial, registrar decisiones y activar las skills correspondientes.
- **`react-vite-mantine`** — `.opencode/skills/react-vite-mantine/SKILL.md`
  - **Exclusiva** para proyectos que hayan seleccionado Mantine y cuya decisión esté registrada en `docs/frontend-decisions.md`.
  - No debe aplicarse en proyectos con otra tecnología visual seleccionada.

Si el usuario elige otra tecnología, se debe crear o adaptar una skill específica para esa tecnología sin modificar innecesariamente las skills existentes.

## 6. Rol del agente frontend

El agente `frontend` es responsable de la interfaz de usuario y del proceso de selección tecnológica. Su comportamiento se resume en tres casos:

### Caso A — Mantine seleccionado

- Utilizar React, Vite y TypeScript.
- Incorporar Mantine y los paquetes complementarios necesarios.
- Consultar el MCP `mantine` para verificar documentación, componentes, propiedades y APIs.
- Activar la skill `react-vite-mantine`.
- Aplicar criterios de accesibilidad, diseño responsive y reutilización de componentes.

### Caso B — Otra biblioteca o framework visual

- Respetar la elección del usuario.
- Investigar la documentación oficial y las versiones compatibles.
- Verificar si existe un MCP disponible para esa tecnología; si existe, proponer su incorporación.
- Crear o adaptar una skill específica para esa tecnología.
- Actualizar las instrucciones del agente `frontend` para reflejar la tecnología elegida.
- No utilizar componentes ni dependencias de Mantine sin autorización expresa.

### Caso C — Proyecto existente

- Inspeccionar `package.json` y las dependencias instaladas.
- Identificar la tecnología visual existente.
- Informar al usuario cuál es la tecnología existente.
- Preguntar si desea conservarla o cambiarla.
- No reemplazar tecnologías existentes sin autorización.

## 7. Persistencia de la decisión

`docs/frontend-decisions.md` es la **fuente de verdad** sobre la decisión tecnológica frontend y está incluido en `instructions` de `opencode.jsonc`, por lo que todos los agentes deben respetarlo.

La decisión debe registrar, como mínimo:

- Framework o biblioteca seleccionada.
- Versión utilizada.
- Fecha de selección.
- Motivo de la elección.
- Dependencias principales.
- MCP utilizado, si corresponde.
- Skill asociada.

Una vez registrada la decisión, los agentes deben consultarla antes de comenzar nuevas tareas frontend y no volver a preguntar si sigue vigente.

Al registrar la primera decisión en `docs/frontend-decisions.md`, actualizar también las secciones "Estado actual" y "Tecnología existente detectada" de ese documento y el estado actual de la sección 1 de este archivo, para que no quede texto contradictorio con la decisión registrada.

## 8. MCP

- `opencode.jsonc` configura el servidor MCP local `mantine` con el comando `npx -y @mantine/mcp-server`, en `mcp.servers.mantine`.
- El MCP `mantine` se consulta cuando se trabaja con Mantine (Caso A) o cuando corresponde verificar documentación de Mantine en el proceso de selección.
- Su presencia en la configuración no implica que Mantine deba usarse ni que se imponga a otros proyectos.
- Para otras tecnologías, verificar si existe un MCP disponible y proponer su incorporación al usuario.
- No modificar MCP existentes sin una justificación clara.

## 9. Flujo de trabajo recomendado del coordinador

1. Analizar el pedido e inspeccionar el repositorio (`AGENTS.md`, `opencode.jsonc`, `docs/frontend-decisions.md`, agentes y skills).
2. Determinar si la tarea involucra frontend; si es así, verificar la decisión registrada en `docs/frontend-decisions.md` y, si no existe, iniciar el proceso de selección antes de implementar.
3. Elaborar un plan y delegar en el agente especializado correspondiente (`frontend`, `backend`, `database` o `qa`).
4. Verificar los resultados, los criterios de aceptación y la coherencia con estas instrucciones.
5. Documentar decisiones y cambios, y presentar un informe con archivos afectados, validaciones ejecutadas, problemas y decisiones pendientes del usuario.

## 10. Estructura del repositorio

```text
Control de gastos/
├── AGENTS.md
├── IMPLEMENTAR_SELECCION_FRAMEWORK_FRONTEND.md
├── prompt_inicial.txt
├── opencode.jsonc
├── docs/
│   └── frontend-decisions.md
└── .opencode/
    ├── agents/
    │   ├── coordinador.md
    │   ├── frontend.md
    │   ├── backend.md
    │   ├── database.md
    │   └── qa.md
    └── skills/
        ├── frontend-framework-selection/
        │   └── SKILL.md
        └── react-vite-mantine/
            └── SKILL.md
```

## 11. Restricciones generales

- No eliminar agentes ni skills existentes.
- No cambiar modelos ni asignaciones de modelos; todos los agentes heredan el modelo de la sesión.
- No modificar MCP existentes salvo necesidad justificada.
- No instalar dependencias de un frontend que todavía no fue seleccionado.
- No realizar push, merge ni operaciones remotas en GitHub.
- No sobrescribir cambios preexistentes del usuario.
- Documentar las decisiones y los cambios realizados.
- No inventar resultados de pruebas ni validaciones.
