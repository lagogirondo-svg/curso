# Tareas de Implementación - Task Manager ICE

División del proyecto en 7 tareas implementables, ordenadas y con criterios de aceptación.

## 1. Setup del proyecto y dependencias
- Objetivo: Inicializar proyecto con Vite + React + TypeScript, instalar MUI y configurar `.env.example`, `tsconfig` y `package.json`.
- Entregables: `package.json`, `vite.config.ts`, `.env.example`, `tsconfig.json`.
- Criterios de aceptación:
  - `npm run dev` inicia sin errores
  - Variables en `.env.example` definidas
  - Aliases configurados en `tsconfig.json`
- Estimación: 1 día

## 2. Tipos, constantes y utilidades
- Objetivo: Crear tipados TypeScript, constantes (prompts, mensajes) y utilidades (validators, formatters, idGenerator).
- Entregables: `src/types/*.ts`, `src/constants/*`, `src/utils/validators.ts`, `src/utils/formatters.ts`, `src/utils/idGenerator.ts`.
- Criterios de aceptación:
  - Tipos fundamentales (`Task`, `ICEScore`) definidos y exportados
  - Validaciones básicas pasan (ej. descripción mínima)
  - Prompts centralizados disponibles para el servicio IA
- Estimación: 0.5 - 1 día

## 3. Hooks y servicios (IA + localStorage)
- Objetivo: Implementar `useLocalStorage`, `useIceCalculator`, `iceApiService` y `useTasks` (lógica CRUD + persistencia).
- Entregables: `src/hooks/useLocalStorage.ts`, `src/hooks/useIceCalculator.ts`, `src/services/iceApiService.ts`, `src/hooks/useTasks.ts`.
- Criterios de aceptación:
  - Crear tarea invoca `iceApiService` y guarda task en localStorage
  - Manejo de errores y fallback (vals por defecto ICE)
  - Hooks cubren create, toggleStatus, delete y carga inicial
- Estimación: 2 días

## 4. Componentes UI: atoms y molecules
- Objetivo: Implementar componentes reutilizables: `LoadingSpinner`, `EmptyState`, `ErrorBanner`, `TaskForm`, `TaskCard`, `FilterBar`.
- Entregables: `src/components/atoms/*`, `src/components/molecules/*`.
- Criterios de aceptación:
  - `TaskForm` puede enviar y muestra estados de loading
  - `TaskCard` muestra ICE y acciones (toggle, delete)
  - Componentes siguen paleta y accesibilidad básica
- Estimación: 1.5 días

## 5. Organisms, layout e integración App
- Objetivo: Construir `TaskList`, `Header`, `MainLayout` y ensamblar `App.tsx` con el hook `useTasks`.
- Entregables: `src/components/organisms/*`, `src/App.tsx`, `src/main.tsx`.
- Criterios de aceptación:
  - Lista muestra tareas ordenadas y filtradas
  - Filtros (todas/pendientes/completadas) y ordenamiento por ICE/fecha funcionan
  - Estadísticas (total, pendientes, completadas) visibles
- Estimación: 1.5 - 2 días

## 6. Integración IA, manejo errores y retries
- Objetivo: Finalizar integración con proveedor IA (OpenAI / Ollama), añadir timeouts, reintentos y mensajes de error amigables.
- Entregables: mejoras en `iceApiService`, mensajes de UI para errores, manejo de rate-limit y retry.
- Criterios de aceptación:
  - Reintento automático 1 vez ante timeout
  - Mensajes claros en UI si falla la IA
  - `.env.local` documentado para API keys
- Estimación: 1 día

## 7. Pulido, pruebas básicas y documentación
- Objetivo: Añadir pruebas unitarias básicas (Jest + React Testing Library), pulir estilos responsivos y completar `README.md`.
- Entregables: `README.md`, tests básicos (`src/__tests__`), ajustes CSS y checklist final.
- Criterios de aceptación:
  - Tests para `useTasks` y `iceApiService` (mocks) pasan
  - README con pasos de setup y ejecución
  - UI responsive en desktop/mobile
- Estimación: 1 - 2 días

---
