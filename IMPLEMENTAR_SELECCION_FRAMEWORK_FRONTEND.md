# IMPLEMENTACIÓN: SELECCIÓN DINÁMICA DEL FRAMEWORK FRONTEND

## 1. Objetivo

Modificar la arquitectura de agentes de OpenCode para que el agente
responsable del frontend consulte al usuario qué framework o biblioteca
de componentes desea utilizar antes de comenzar el desarrollo de cada
sistema.

La tecnología predeterminada será Mantine, pero nunca deberá imponerse
sin consultar previamente.

La implementación debe ser realizada íntegramente por los agentes de
OpenCode. No solicitar al usuario que edite archivos manualmente.

## 2. Instrucciones para el coordinador

Actuá como coordinador técnico y ejecutá esta tarea de principio a fin.

Antes de modificar cualquier archivo:

1.  Inspeccioná la estructura completa del repositorio.
2.  Leé AGENTS.md.
3.  Revisá los agentes existentes en `.opencode/agents/`.
4.  Revisá las skills existentes en `.opencode/skills/`.
5.  Inspeccioná la configuración `opencode.jsonc`.
6.  Identificá posibles instrucciones duplicadas o contradictorias.
7.  Elaborá un plan de implementación.

Delegá las tareas a los agentes especializados cuando corresponda.

No reemplaces archivos completos innecesariamente. Conservá las
configuraciones, responsabilidades y funcionalidades existentes.

## 3. Comportamiento requerido del agente frontend

El agente `frontend` deberá incorporar obligatoriamente un proceso de
selección tecnológica antes de desarrollar un frontend nuevo.

La primera interacción deberá consultar:

**¿Qué framework o biblioteca de componentes visuales querés utilizar en
este sistema?**

Opciones sugeridas:

1.  Mantine (opción predeterminada y recomendada).
2.  Material UI.
3.  Ant Design.
4.  Chakra UI.
5.  Tailwind CSS.
6.  Otra tecnología indicada por el usuario.

La consulta debe ser conversacional, no una selección automática.

Si el usuario no tiene preferencias, recomendar Mantine.

No comenzar la implementación de componentes visuales hasta obtener la
decisión del usuario.

## 4. Reglas de selección

### Caso A: Mantine

Si el usuario selecciona Mantine:

-   Utilizar React, Vite y TypeScript.
-   Incorporar Mantine y sus paquetes complementarios necesarios.
-   Consultar el MCP de Mantine para verificar documentación,
    componentes, propiedades y APIs.
-   Activar la skill `react-vite-mantine`.
-   Aplicar criterios de accesibilidad, diseño responsive y
    reutilización de componentes.

### Caso B: Otra biblioteca

Si el usuario selecciona otra tecnología:

-   Respetar la elección.
-   Investigar la documentación oficial y las versiones compatibles.
-   Verificar si existe un MCP disponible para esa tecnología.
-   Si existe, proponer su incorporación.
-   Crear o adaptar una skill específica para esa tecnología.
-   Actualizar las instrucciones del agente frontend.
-   No utilizar componentes ni dependencias de Mantine salvo
    autorización expresa.

### Caso C: Proyecto existente

Si el repositorio ya contiene un frontend:

-   Inspeccionar package.json y las dependencias instaladas.
-   Identificar la tecnología visual utilizada.
-   Informar al usuario cuál es la tecnología existente.
-   Preguntar si desea conservarla o cambiarla.
-   No reemplazar tecnologías existentes sin autorización.

## 5. Persistencia de la decisión

La elección debe registrarse dentro del monorepo.

Crear o actualizar:

`docs/frontend-decisions.md`

El documento deberá registrar:

-   Framework o biblioteca seleccionada.
-   Versión utilizada.
-   Fecha de selección.
-   Motivo de la elección.
-   Dependencias principales.
-   MCP utilizado, si corresponde.
-   Skill asociada.

Una vez registrada la decisión, los agentes deberán consultarla antes de
comenzar nuevas tareas frontend.

No volver a preguntar en cada interacción si la decisión ya está
registrada y el usuario no solicita cambiarla.

Si el usuario solicita cambiar de framework, consultar las consecuencias
y preparar un plan de migración antes de modificar dependencias o
componentes.

## 6. Skills

Revisar las skills existentes.

Crear una skill general:

`frontend-framework-selection/SKILL.md`

Esta skill deberá contener el procedimiento para:

-   Detectar proyectos nuevos y existentes.
-   Consultar preferencias.
-   Recomendar tecnologías.
-   Verificar documentación oficial.
-   Registrar decisiones.
-   Activar las skills correspondientes.

Mantener `react-vite-mantine/SKILL.md` exclusivamente para proyectos que
hayan seleccionado Mantine.

Si se seleccionan otras tecnologías, preparar skills específicas sin
modificar innecesariamente las existentes.

## 7. Reglas generales de arquitectura

Actualizar `AGENTS.md` para que todos los agentes respeten las
decisiones tecnológicas registradas.

El stack general seguirá siendo:

-   React.
-   Vite.
-   TypeScript.
-   Biblioteca visual seleccionable.
-   Python.
-   FastAPI.
-   MariaDB.
-   SQLAlchemy.
-   Alembic.
-   GitHub.

React y Vite seguirán siendo la base del frontend. La selección afecta a
la biblioteca o framework de interfaz visual, no a la arquitectura
general.

## 8. Validaciones

Al finalizar:

1.  Verificar que OpenCode reconoce los agentes.
2.  Verificar que reconoce las skills.
3.  Revisar que no existan instrucciones contradictorias.
4.  Comprobar que Mantine no sea impuesto automáticamente.
5.  Comprobar que la selección se consulte solamente cuando corresponda.
6.  Comprobar que la decisión quede documentada.
7.  Verificar que los demás agentes mantengan sus responsabilidades
    originales.

No inventar resultados de pruebas.

## 9. Restricciones

-   No eliminar agentes existentes.
-   No eliminar skills existentes.
-   No cambiar modelos locales ni cloud.
-   No modificar las asignaciones de modelos.
-   No modificar MCP existentes salvo que sea necesario y esté
    justificado.
-   No instalar dependencias de un frontend que todavía no fue
    seleccionado.
-   No realizar push, merge ni operaciones remotas en GitHub.
-   No sobrescribir cambios preexistentes del usuario.

## 10. Entregable final

La implementación deberá incluir:

1.  Agente frontend actualizado.
2.  Skill general de selección de framework.
3.  Skill específica de Mantine.
4.  AGENTS.md actualizado.
5.  Documentación de decisiones frontend.
6.  Configuración de OpenCode coherente.
7.  Informe de cambios realizados.

Al finalizar, presentar un informe con:

-   Archivos creados.
-   Archivos modificados.
-   Agentes y skills actualizados.
-   Validaciones ejecutadas.
-   Problemas encontrados.
-   Decisiones que requieren intervención del usuario.

**IMPORTANTE:** Ejecutá la implementación directamente en el
repositorio. No te limites a proponer instrucciones, ejemplos o
fragmentos de código. Tu objetivo es dejar la arquitectura modificada y
funcional.
