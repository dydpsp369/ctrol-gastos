---
name: Selección de framework frontend
description: "Usar antes de iniciar o continuar cualquier tarea de frontend. Detecta si el proyecto es nuevo o existente, consulta la preferencia de framework o biblioteca de componentes visuales, recomienda Mantine solo si el usuario no tiene preferencias, registra la decisión en docs/frontend-decisions.md y activa la skill específica de la tecnología elegida. Mantine es la opción recomendada por defecto, pero nunca se impone sin consultar."
---

# Selección de framework / biblioteca de componentes frontend

## Cuándo usar esta skill

Usala **siempre antes de iniciar o continuar cualquier tarea de frontend**, incluyendo:

- Crear una aplicación frontend desde cero.
- Agregar pantallas, componentes, formularios o estilos a un frontend existente.
- Cambiar la biblioteca visual de un proyecto.
- Retomar un proyecto después de una pausa (para reconfirmar que la decisión registrada sigue vigente).

Esta skill decide **qué biblioteca de componentes visuales** se usa. **No** decide el stack base: React + Vite + TypeScript siguen siendo la base obligatoria del frontend. Python, FastAPI, MariaDB, SQLAlchemy, Alembic y GitHub son parte de la arquitectura general y no se ven afectados.

## Paso 0 — Lectura previa obligatoria

1. Leer `AGENTS.md`.
2. Leer `docs/frontend-decisions.md` (si no existe, el proyecto no tiene decisión registrada).
3. Leer `package.json`, el lockfile y la estructura del repositorio para entender el estado real del frontend.

## Paso 1 — Detección de proyecto nuevo vs. existente

### Señales de proyecto nuevo (sin frontend)

- No existe `package.json`, o existe pero sin `react`, `vite` ni `typescript`.
- No existe `src/`, `index.html`, `vite.config.*` ni `node_modules`.
- No existe `docs/frontend-decisions.md` con una decisión activa.

→ Ir al **Paso 3 (consulta de preferencias)**.

### Señales de proyecto existente (con frontend)

- Existe `package.json` con `react`, `vite` o `typescript` en `dependencies`/`devDependencies`.
- Existen archivos de entrada (`src/main.tsx`, `src/App.tsx`, `index.html`) y configuración de Vite.
- Existen dependencias de una biblioteca visual: `@mantine/*`, `@mui/*`, `antd`, `@chakra-ui/*`, `tailwindcss`, `styled-components`, `@emotion/*`, `bootstrap`, etc.

Para identificar la tecnología **realmente en uso** (no solo la declarada):

- Revisar los `import` de componentes en `src/`.
- Buscar providers en el punto de entrada (`MantineProvider`, `ThemeProvider`, `ConfigProvider`, `ChakraProvider`).
- Revisar archivos de tema y estilos globales.
- Revisar `postcss.config.*`, `tailwind.config.*`, `vite.config.*`.

→ Ir al **Paso 2**.

### Señales de decisión ya registrada

Si `docs/frontend-decisions.md` contiene una decisión **activa** (framework/biblioteca, versión, fecha, motivo, dependencias, MCP, skill) y el usuario **no pidió cambiarla**:

- **No volver a preguntar.**
- Aplicar esa decisión.
- Activar la skill asociada (ver Paso 6).
- Informar en una línea qué tecnología se está usando y continuar.

## Paso 2 — Proyecto existente: informar y preguntar

1. Informar al usuario cuál es la tecnología visual detectada y su versión.
2. Preguntar si desea **conservarla** o **cambiarla**.
3. Si la conserva: registrar/confirmar la decisión en `docs/frontend-decisions.md` (Paso 7) y continuar con la skill correspondiente.
4. Si quiere cambiarla: ir al **Paso 8 (cambio de framework)**.
5. Nunca reemplazar la tecnología existente sin autorización explícita.

## Paso 3 — Consulta de preferencias (proyecto nuevo)

La consulta es **obligatoria y conversacional**. Usar la herramienta `question` si está disponible en la sesión; si no, preguntar en texto y esperar la respuesta.

Pregunta exacta:

> ¿Qué framework o biblioteca de componentes visuales querés utilizar en este sistema?

Opciones:

1. **Mantine** (opción predeterminada y recomendada)
2. **Material UI**
3. **Ant Design**
4. **Chakra UI**
5. **Tailwind CSS**
6. **Otra tecnología** indicada por el usuario

Reglas:

- **Nunca seleccionar automáticamente.** Ni siquiera Mantine.
- Si el usuario no tiene preferencias o pide una recomendación: **recomendar Mantine** y justificarlo brevemente (ecosistema completo, TypeScript de primera clase, accesibilidad y theming integrados, MCP oficial de documentación, buena integración con Vite).
- Si elige "Otra tecnología": pedir el nombre exacto y la versión si la conoce.
- **No instalar dependencias de un frontend que todavía no fue seleccionado.**
- **No comenzar la implementación de componentes visuales** hasta obtener la respuesta.

## Paso 4 — Caso A: el usuario elige Mantine

1. Stack: **React + Vite + TypeScript**.
2. Incorporar Mantine (`@mantine/core`, `@mantine/hooks`) y solo los paquetes complementarios necesarios (`@mantine/form`, `@mantine/dates`, `@mantine/notifications`, `@mantine/charts`, `@mantine/modals`, etc.).
3. Configurar PostCSS con `postcss-preset-mantine` y `postcss-simple-vars` (breakpoints `36em` / `48em` / `62em` / `75em` / `88em`).
4. Importar `@mantine/core/styles.css` y los `styles.css` de cada paquete usado; envolver la app con `MantineProvider` y un tema creado con `createTheme`.
5. **Consultar el MCP de Mantine** (servidor `mantine` en `opencode.jsonc`) para verificar componentes, props y APIs antes de escribir código. Herramientas: `search_docs`, `get_item_doc`, `get_item_props`, `list_items`, `get_api`. Fallback: `https://mantine.dev/llms.txt` o `https://mantine.dev`.
6. Activar la skill **`react-vite-mantine`** y seguirla.
7. Aplicar accesibilidad, diseño responsive y reutilización de componentes.
8. Registrar la decisión (Paso 7) con `MCP utilizado: mantine` y `Skill asociada: react-vite-mantine`.

## Paso 5 — Caso B: el usuario elige otra tecnología

1. **Respetar la elección.** No sustituirla por Mantine ni sugerir Mantine como reemplazo.
2. Investigar la **documentación oficial** de esa tecnología y las **versiones compatibles** con la base React + Vite + TypeScript **antes** de instalar.
3. Verificar si existe un **MCP** para esa tecnología (repositorio oficial, paquete npm, servidor MCP documentado). Si existe, **proponer** su incorporación al usuario; la modificación de `opencode.jsonc` la ejecuta el coordinador con autorización.
4. **Crear o adaptar una skill específica** en `.opencode/skills/<nombre-tecnologia>/SKILL.md`, con: verificación de versión, instalación, configuración, patrones de componentes, accesibilidad, theming, uso de MCP si aplica y verificación de documentación oficial.
5. **Actualizar las instrucciones del agente frontend** (`.opencode/agents/frontend.md`) si la tecnología cambia pasos operativos concretos. Cambios mínimos, sin contradicciones y sin borrar reglas generales.
6. **No usar componentes ni dependencias de Mantine** salvo autorización expresa del usuario.
7. Registrar la decisión (Paso 7) con la skill creada.

## Paso 6 — Activación de la skill correspondiente

| Tecnología seleccionada | Skill a activar |
| --- | --- |
| Mantine | `react-vite-mantine` |
| Otra tecnología | skill específica creada o adaptada en el Paso 5 |

Si la skill específica no existe, crearla **antes** de implementar componentes. No implementar componentes visuales sin una skill que documente el procedimiento de esa tecnología.

## Paso 7 — Registro de la decisión en `docs/frontend-decisions.md`

Crear el archivo si no existe. Registrar, como mínimo:

- **Framework o biblioteca seleccionada** (nombre exacto).
- **Versión utilizada** (la real instalada, no la supuesta).
- **Fecha de selección** (ISO `YYYY-MM-DD`).
- **Motivo de la elección**.
- **Dependencias principales** (paquetes y versiones).
- **MCP utilizado**, si corresponde (por ejemplo `mantine`).
- **Skill asociada** (por ejemplo `react-vite-mantine`).

Reglas:

- Marcar explícitamente cuál es la **decisión activa**.
- Mantener el historial de decisiones anteriores (no borrar).
- Al instalar o actualizar dependencias, **actualizar la versión registrada** con la real.
- Al registrar la primera decisión, actualizar también las secciones "Estado actual" y "Tecnología existente detectada" de `docs/frontend-decisions.md` y el estado actual de `AGENTS.md` (sección 1), para que no quede texto contradictorio con la decisión registrada.

Usar la plantilla y la tabla de `docs/frontend-decisions.md` sin inventar valores. Completar con datos reales:

```text
- Framework o biblioteca seleccionada: <tecnología elegida por el usuario>
- Versión utilizada: <versión real instalada, verificada en package.json>
- Fecha de selección: <AAAA-MM-DD>
- Motivo de la elección: <motivo real>
- Dependencias principales: <paquetes y versiones reales instaladas>
- MCP utilizado: <nombre del MCP> / No aplica / pendiente de verificar
- Skill asociada: <skill activada>
- Sistema / frontend: <nombre o ruta del sistema>
- Estado: Vigente
- Autorización del usuario para el cambio (cuando corresponda): <sí/no, detalle>
```

Agregar además la fila correspondiente en la tabla "Decisiones registradas" y la entrada en el "Historial de cambios" del documento.

## Paso 8 — Pedido de cambio de framework

Si el usuario pide cambiar la biblioteca visual:

1. **No modificar dependencias ni componentes todavía.**
2. Analizar y comunicar las **consecuencias**: componentes a reescribir, tema y estilos a migrar, tests afectados, esfuerzo estimado, riesgos de regresión, impacto en entregas.
3. Preparar un **plan de migración por etapas**: instalar la nueva biblioteca en paralelo, convivencia temporal, migración pantalla por pantalla, limpieza de la anterior.
4. Pedir **autorización explícita** antes de tocar `package.json`, instalar/desinstalar paquetes o reescribir componentes.
5. Con la autorización: ejecutar el plan, actualizar `docs/frontend-decisions.md` y crear/adaptar la skill de la nueva tecnología.
6. Nunca dejar dos bibliotecas visuales activas de forma permanente sin una decisión registrada que lo justifique.

## Reglas invariantes

- **Mantine es la opción recomendada por defecto, pero NUNCA se impone sin consultar.**
- **No se instalan dependencias de un frontend no seleccionado.**
- La selección afecta a la capa visual, no a la arquitectura general (React + Vite + TypeScript se mantienen).
- Si hay una decisión registrada y vigente, **no se vuelve a preguntar** salvo que el usuario pida cambiarla.
- Toda decisión se documenta antes de implementar.
- Ante duda entre dos tecnologías, preguntar; nunca asumir.
- No inventar resultados de pruebas, builds ni validaciones.
