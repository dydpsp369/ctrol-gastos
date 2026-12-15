# Decisiones de frontend

## 1. Propósito

Este documento es la **fuente de verdad** del repositorio para las decisiones
sobre la tecnología visual del frontend (framework o biblioteca de componentes
visuales). Registra qué tecnología se eligió para cada sistema o frontend, con
qué versión, bajo qué motivo, con qué dependencias, MCP y skill asociados.

Los agentes deben consultarlo **antes de comenzar cualquier tarea frontend**.
Si la decisión vigente ya está registrada aquí, se aplica sin volver a
preguntar al usuario. Si no existe una decisión registrada, el agente frontend
debe consultar al usuario y registrar la elección antes de implementar.

> La selección afecta a la biblioteca o framework de interfaz visual, no a la
> arquitectura general del stack (React, Vite y TypeScript como base del
> frontend; Python, FastAPI, MariaDB, SQLAlchemy y Alembic en el backend).

## 2. Estado actual

**Fecha de referencia:** 2026-12-15

- **Estado:** sin decisión registrada.
- **Pendiente:** consulta al usuario al iniciar el primer frontend.
- **Aclaración importante:** NO se ha preseleccionado Mantine ni ninguna otra
  tecnología. Mantine es únicamente la opción predeterminada/recomendada que
  se propone si el usuario no tiene preferencia, pero nunca se impone sin
  consulta previa.
- **Estado del proyecto:** no existe frontend ni dependencias instaladas en el
  repositorio.

## 3. Tecnología existente detectada

**Ninguna** al 2026-12-15.

No existe `package.json` ni código de frontend en el repositorio, por lo que no
hay frameworks, bibliotecas de componentes ni dependencias visuales
instaladas que deban conservarse o migrarse.

Si en el futuro el repositorio ya contiene un frontend, el agente debe
inspeccionar `package.json` y las dependencias instaladas, identificar la
tecnología visual utilizada, informar al usuario y preguntar si desea
conservarla o cambiarla antes de modificar nada.

## 4. Reglas de uso del registro

- Antes de una tarea frontend, leer este documento y, si corresponde, la skill
  `frontend-framework-selection`.
- Si existe una decisión vigente para el sistema/frontend, aplicarla sin volver
  a preguntar, salvo que el usuario solicite cambiarla.
- Si no existe decisión registrada, el agente frontend debe consultar al
  usuario con una pregunta conversacional (no una selección automática),
  ofreciendo las opciones: **Mantine** (recomendada si no hay preferencia),
  **Material UI**, **Ant Design**, **Chakra UI**, **Tailwind CSS** u **Otra**
  tecnología indicada por el usuario. Luego debe registrar aquí la elección y
  recién entonces implementar.
- No usar componentes ni dependencias de Mantine si la decisión registrada es
  otra tecnología, salvo autorización expresa del usuario.
- Ante un pedido de cambio de framework: analizar consecuencias, presentar un
  plan de migración, obtener autorización del usuario y actualizar este
  registro **antes** de modificar dependencias o componentes.
- Registrar las versiones reales instaladas (no las de ejemplo) y actualizar el
  registro si cambian.
- Si el usuario elige una tecnología sin MCP configurado, verificar si existe
  un MCP oficial y proponer su incorporación antes de darlo por disponible.

## 5. Decisiones registradas

| Fecha | Sistema / frontend | Framework o biblioteca | Versión | Motivo de la elección | Dependencias principales | MCP utilizado | Skill asociada | Estado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| — | — | Sin decisión registrada | — | Pendiente de consulta al usuario al iniciar el primer frontend | — | — | — | Pendiente de consulta |

> No inventar datos en esta tabla. Cada fila debe completarse únicamente con
> información confirmada por el usuario y verificada contra las versiones
> realmente instaladas.

## 6. MCP disponibles

- `opencode.jsonc` deja configurado el servidor MCP oficial local
  `mantine` (`npx -y @mantine/mcp-server`) para consultar la documentación de
  Mantine cuando el usuario elija Mantine.
- La disponibilidad de este MCP **no implica** que Mantine haya sido
  seleccionado ni instalado; es una herramienta de consulta disponible.
- Para otras tecnologías, el agente debe verificar si existe un MCP disponible
  y proponer su incorporación al usuario. Al 2026-12-15 no se registra ningún
  otro MCP para tecnologías de frontend.
- El MCP efectivamente utilizado por cada sistema debe quedar anotado en la
  tabla de decisiones registradas.

## 7. Plantilla: Registrar nueva decisión

Copiar este bloque una sola vez por cada decisión, completando todos los
campos. Reemplazar los placeholders y no dejar campos vacíos (usar
"No aplica" cuando corresponda).

```text
- Framework o biblioteca seleccionada: <...>
- Versión utilizada: <versión real instalada, verificada en package.json>
- Fecha de selección: <AAAA-MM-DD>
- Motivo de la elección: <...>
- Dependencias principales: <paquetes y versiones reales instaladas>
- MCP utilizado: <nombre del MCP> / No aplica / pendiente de verificar
- Skill asociada: <nombre de la skill activada>
- Sistema / frontend: <nombre o ruta del sistema>
- Estado: <Vigente / Reemplazada>
- Autorización del usuario para el cambio (cuando corresponda): <sí/no, detalle>
```

Al registrar la decisión, agregar también la fila correspondiente en la tabla
"Decisiones registradas" y una entrada en el "Historial de cambios". Si la
decisión reemplaza a una anterior, marcar la anterior como **Reemplazada**.

Al registrar la **primera** decisión, actualizar además las secciones 2
("Estado actual") y 3 ("Tecnología existente detectada") de este documento y el
estado actual descrito en `AGENTS.md` (sección 1), para que no quede texto
contradictorio con la decisión registrada.

## 8. Historial de cambios

| Fecha | Cambio |
| --- | --- |
| 2026-12-15 | Creación del registro; sin decisión de framework registrada (pendiente de consulta al usuario). |
| 2026-12-15 | Alta de la sección "MCP disponibles": MCP local `mantine` configurado en `opencode.jsonc`, sin implicar selección de Mantine. |
