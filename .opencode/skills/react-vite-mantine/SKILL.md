---
name: React + Vite + Mantine
description: "Usar EXCLUSIVAMENTE cuando el usuario eligió Mantine de forma explícita y esa decisión está registrada en docs/frontend-decisions.md. Cubre instalación y configuración de Mantine sobre React + Vite + TypeScript, verificación de versiones vigentes, uso obligatorio del MCP mantine para consultar componentes y APIs, buenas prácticas de accesibilidad, responsive y theming, y registro de la decisión. No aplicar Mantine por defecto ni en proyectos que eligieron otra tecnología."
---

# React + Vite + Mantine

## Condición de uso (excluyente)

Usá esta skill **solo** si el usuario **eligió Mantine explícitamente** (por ejemplo, al responder la consulta de selección) **y** esa decisión está registrada en `docs/frontend-decisions.md`.

Si el usuario pide Mantine de forma directa pero todavía no hay decisión registrada, primero ejecutá la skill `frontend-framework-selection`, registrá la decisión en `docs/frontend-decisions.md` y recién después aplicá esta skill. Si no hay decisión registrada, consultá al usuario antes de instalar nada.

**No** uses esta skill por defecto, ni como recomendación silenciosa, ni en proyectos que eligieron otra biblioteca.

## 1. Verificación previa

Antes de instalar o escribir código:

1. Leer `docs/frontend-decisions.md` y confirmar que la decisión activa es **Mantine**.
2. Confirmar el stack: **React + Vite + TypeScript**.
3. Confirmar que el proyecto no tiene otra biblioteca visual ya instalada y activa (`@mui/*`, `antd`, `@chakra-ui/*`, etc.). Si la tiene, no la reemplaces sin autorización: aplicá el procedimiento de cambio de framework.
4. Verificar la versión de Node disponible (`node -v`), porque el MCP oficial requiere Node >= 22.
5. **Verificar las versiones vigentes antes de instalar** (ver sección 2). No asumas versiones de memoria.

## 2. Datos verificados al 2026-12-15

Estos datos son un punto de partida; **siempre reconfirmalos** con `npm view` o la documentación oficial antes de instalar:

- **Mantine `9.9.1`** es la última versión publicada en npm.
- **`@mantine/core` 9.9.1** requiere peer dependency **React `^19.2.0`** (instalar React 19 en el proyecto).
- **MCP oficial `@mantine/mcp-server` 9.9.1** requiere **Node >= 22**.

Comandos de verificación recomendados:

```bash
npm view @mantine/core version
npm view @mantine/core peerDependencies
npm view @mantine/mcp-server version engines
node -v
```

Si las versiones cambiaron, usar la última estable y registrar la versión **realmente instalada** en `docs/frontend-decisions.md`.

## 3. Instalación

### 3.1 Scaffold con Vite (proyecto nuevo)

```bash
npm create vite@latest mi-app -- --template react-ts
cd mi-app
npm install
```

### 3.2 Dependencias de Mantine

```bash
npm install @mantine/core @mantine/hooks
```

Paquetes complementarios: instalar **solo si la tarea los necesita**.

```bash
npm install @mantine/form @mantine/dates @mantine/notifications @mantine/modals @mantine/charts
```

Otros disponibles: `@mantine/spotlight`, `@mantine/code-highlight`, `@mantine/dropzone`, `@mantine/carousel`, `@mantine/tiptap`, `@mantine/nprogress`.

### 3.3 Dependencias de desarrollo (PostCSS)

```bash
npm install -D postcss postcss-preset-mantine postcss-simple-vars
```

### 3.4 `postcss.config.cjs`

```js
module.exports = {
  plugins: {
    'postcss-preset-mantine': {},
    'postcss-simple-vars': {
      variables: {
        'mantine-breakpoint-xs': '36em',
        'mantine-breakpoint-sm': '48em',
        'mantine-breakpoint-md': '62em',
        'mantine-breakpoint-lg': '75em',
        'mantine-breakpoint-xl': '88em',
      },
    },
  },
};
```

## 4. Configuración de la aplicación

### 4.1 Importación de estilos

En el punto de entrada (por ejemplo `src/main.tsx`), importar **siempre** los estilos de cada paquete usado:

```tsx
import '@mantine/core/styles.css';

// Solo si se usan esos paquetes:
import '@mantine/dates/styles.css';
import '@mantine/notifications/styles.css';
import '@mantine/charts/styles.css';
import '@mantine/code-highlight/styles.css';
import '@mantine/dropzone/styles.css';
import '@mantine/carousel/styles.css';
import '@mantine/tiptap/styles.css';
```

### 4.2 `MantineProvider` y tema

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { MantineProvider, createTheme } from '@mantine/core';
import '@mantine/core/styles.css';
import App from './App';

const theme = createTheme({
  primaryColor: 'blue',
  fontFamily: 'Inter, sans-serif',
  defaultRadius: 'md',
});

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <MantineProvider theme={theme} defaultColorScheme="auto">
      <App />
    </MantineProvider>
  </StrictMode>,
);
```

Centralizar el tema en un archivo propio (`src/theme.ts`) cuando el proyecto crece.

## 5. Uso obligatorio del MCP de Mantine

El servidor MCP `mantine` está configurado en `opencode.jsonc`. **Usalo antes de escribir código** para verificar documentación, componentes, propiedades y APIs:

| Herramienta | Para qué |
| --- | --- |
| `search_docs` | Buscar en la documentación oficial de Mantine. |
| `get_item_doc` | Obtener la documentación de un componente o ítem. |
| `get_item_props` | Verificar las props reales de un componente. |
| `list_items` | Listar componentes/ítems disponibles. |
| `get_api` | Consultar la API de un componente o hook. |

Reglas:

- No inventes props, variantes ni APIs. Si no lo verificaste en el MCP o en la documentación, no lo uses.
- Si el MCP no está disponible o falla, usar la documentación oficial como **fallback**: `https://mantine.dev/llms.txt` o `https://mantine.dev`, y avisar al usuario que el MCP no respondió.
- Si el MCP no está configurado, informalo al coordinador para que evalúe incorporarlo (no edites `opencode.jsonc` por tu cuenta).

## 6. Buenas prácticas

### Accesibilidad

- HTML semántico y componentes de Mantine con sus props de accesibilidad (`aria-*`, `label`, `description`, `error`).
- Navegación completa por teclado y foco visible.
- Todo input con etiqueta (`label`), no solo placeholder.
- Contraste suficiente; no depender solo del color para transmitir estado.
- Mensajes de error asociados al campo correspondiente.

### Diseño responsive

- Mobile first; usar los breakpoints del tema (`xs` 36em, `sm` 48em, `md` 62em, `lg` 75em, `xl` 88em).
- Preferir props responsive de Mantine (`visibleFrom`, `hiddenFrom`, `Grid`, `SimpleGrid`, `Flex`) antes que media queries ad hoc.
- Probar en anchos pequeños, medianos y grandes.

### Reutilización de componentes

- Componentes compartidos en `src/components/` con props tipadas.
- Variantes por props en lugar de duplicar markup.
- Layouts y shells reutilizables (`AppShell`) en un único lugar.
- Hooks propios para lógica repetida (`useDisclosure`, `useForm` de `@mantine/form`).

### Theming y estilos

- Tokens del tema (colores, espaciado, tipografía, radios) en lugar de valores mágicos.
- Estilos con CSS Modules + variables de Mantine, o props de estilo de Mantine; evitar CSS global suelto.
- Definir el tema una sola vez y consumirlo con `useMantineTheme()` / `useComputedColorScheme()`.

### TypeScript

- Props tipadas, sin `any` innecesarios.
- Tipar respuestas de API y estado del cliente.
- Usar los tipos exportados por Mantine cuando aplique.

## 7. Registro de la decisión

Después de instalar y configurar, crear o actualizar `docs/frontend-decisions.md` con:

- Framework / biblioteca: **Mantine**
- Versión: la **realmente instalada** (verificar con `npm list @mantine/core`)
- Fecha de selección: `YYYY-MM-DD`
- Motivo de la elección
- Dependencias principales (con versiones)
- MCP utilizado: **`mantine`** (`@mantine/mcp-server`)
- Skill asociada: **`react-vite-mantine`**

Mantener el historial de decisiones anteriores y marcar cuál es la decisión activa.

## 8. Checklist de cierre

1. ¿La decisión Mantine está registrada y es la activa?
2. ¿React 19 + Vite + TypeScript están configurados y el build funciona?
3. ¿PostCSS con `postcss-preset-mantine` y `postcss-simple-vars` configurado?
4. ¿Estilos de `@mantine/core` y de cada paquete usado importados?
5. ¿`MantineProvider` + `createTheme` envolviendo la app?
6. ¿Componentes, props y APIs verificados en el MCP `mantine` (o en la documentación oficial como fallback)?
7. ¿Accesibilidad, responsive y reutilización aplicados?
8. ¿Versión real instalada registrada en `docs/frontend-decisions.md`?

No inventes resultados de build, tests ni validaciones: informá solo lo que ejecutaste.
