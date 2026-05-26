# MVP: Gestor de Tareas Inteligente con Modelo ICE

## 📋 Descripción General

Un gestor de tareas simple basado en React que utiliza IA para calcular automáticamente puntuaciones **ICE (Impact, Confidence, Ease)** a partir de descripciones textuales de tareas. Diseñado como proyecto educativo para curso de React con arquitectura sin backend.

**Versión:** 1.0 MVP  
**Fecha:** Mayo 2026  
**Stack:** React, Vite/CRA, API IA Gratuita, Local Storage (sin persistencia real)

---

## 🎯 Objetivos del MVP

1. **Aprender React:** Dominar hooks (useState, useEffect, useContext), componentes, estado local y efectos
2. **Integración con IA:** Consumir API gratuita para enriquecer datos
3. **Prototipado rápido:** Validar concepto en máximo 2-3 sprints
4. **Mantener simplicidad:** Código limpio, sin complejidades innecesarias

---

## ✅ Características Incluidas

### 1. Gestión Básica de Tareas

#### Crear Tarea
- **Input:** Campo de texto para descripción de la tarea
- **Acción:** Botón "Crear Tarea"
- **Flujo:**
  1. Usuario ingresa descripción (ej: "Implementar login con Google")
  2. Al click en "Crear", se llama a API de IA para calcular ICE
  3. Se muestra loading mientras se procesa
  4. Se agrega la tarea a la lista con valores ICE

#### Datos de Tarea
```
{
  id: UUID o timestamp
  descripcion: string
  ice: {
    impact: number (1-10)
    confidence: number (1-10)
    ease: number (1-10)
    score: number (calculado: (impact + confidence + ease) / 3)
  }
  estado: "pendiente" | "completada"
  fechaCreacion: timestamp
  fechaActualizacion: timestamp
}
```

#### Listar Tareas
- Mostrar todas las tareas en tabla/grid
- Ordenar por: puntuación ICE (descendente), fecha creación
- Filtros simples: "Todas", "Pendientes", "Completadas"
- Columnas: Descripción, Impact, Confidence, Ease, Score, Acciones

#### Marcar como Completada
- Botón toggle en cada tarea: "Pendiente" → "Completada"
- Visual feedback: cambio de color o tachado
- La tarea permanece en la lista (no se elimina)

#### Eliminar Tarea
- Botón "Eliminar" por tarea
- Confirmación visual/modal simple

### 2. Cálculo de ICE con IA

#### Prompt a API de IA
```
Analiza la siguiente descripción de tarea y proporciona una puntuación ICE:

TAREA: "{descripcion}"

IMPACTO (1-10): ¿Cuánto impacto tendrá completar esta tarea en el negocio/proyecto?
CONFIANZA (1-10): ¿Qué tan confiado estás en poder completar esta tarea?
FACILIDAD (1-10): ¿Qué tan fácil es completar esta tarea (1=muy difícil, 10=muy fácil)?

Responde en formato JSON:
{
  "impact": <número>,
  "confidence": <número>,
  "ease": <número>,
  "razonamiento": "<explicación breve>"
}
```

#### API Recomendadas (Gratuitas)
- **Opción 1:** OpenAI API (modelo: gpt-3.5-turbo) - Tier gratuito limitado
- **Opción 2:** Hugging Face Inference API (modelo: Mistral-7B) - Gratuito con limitaciones
- **Opción 3:** Google Generative AI (Gemini) - Tier gratuito
- **Opción 4:** Ollama (local, sin costos) - Mejor para desarrollo

**Estrategia:** Usar variables de entorno para API key, permitir cambio fácil entre APIs

#### Flujo de Llamada
1. Usuario crea tarea
2. Frontend llama a API IA (con descripción)
3. Parsea respuesta JSON
4. Almacena puntuaciones en estado local
5. Muestra tarea con ICE en interfaz

### 3. Interfaz de Usuario

#### Componentes React Principales
```
App (componente raíz)
├── Header (encabezado con título)
├── TaskForm (formulario crear tarea)
│   ├── TextInput
│   └── SubmitButton
├── FilterBar (filtros simples)
│   ├── FilterButton
│   ├── SortDropdown
│   └── StatsCounter
└── TaskList (contenedor de tareas)
    └── TaskCard (cada tarea)
        ├── TaskDescription
        ├── ICEDisplay
        ├── StatusToggle
        └── DeleteButton

utilities/
├── iceCalculator.js (lógica IA)
├── constants.js (valores por defecto)
└── mockData.js (datos de ejemplo)
```

#### Vistas

**Vista Principal (Lista de Tareas)**
- Header con título "Gestor de Tareas ICE"
- Formulario para crear tarea (top)
- Barra de filtros (abajo del formulario)
- Lista de tareas en tabla/grid
- Información de conteo (total, pendientes, completadas)
- Mensajes de estado (loading, error, vacío)

**Estados UI**
- **Inicial:** Lista vacía, botón "Crear primer tarea"
- **Loading:** Spinner mientras se calcula ICE
- **Error:** Mensaje simple si falla llamada IA (ej: "No se pudo conectar a IA, intenta de nuevo")
- **Éxito:** Tarea aparece con ICE calculado

### 4. Almacenamiento Local

- **Medio:** localStorage del navegador
- **Alcance:** Almacenar tareas del usuario actual (sin autenticación)
- **Formato:** JSON stringificado
- **Ciclo de vida:** 
  - Se carga al iniciar la app
  - Se actualiza cada vez que hay cambio en tareas
  - **NO ES PERSISTENCIA REAL:** Se pierde si usuario borra cache o usa incógnito

---

## ❌ Características Excluidas

### No Incluidas en MVP (Out of Scope)

| Característica | Razón |
|---|---|
| **Backend/Server** | API llamadas solo a terceros (IA), datos en cliente |
| **Autenticación** | Sin login/register, una sesión por navegador |
| **Base de Datos** | Solo localStorage, datos efímeros |
| **Persistencia Real** | No se sincronizan servidores, se pierden datos al limpiar cache |
| **Paginación** | MVP soporta <100 tareas sin problemas |
| **Multiusuario** | Un usuario por navegador/localStorage |
| **Sistema de Tags** | Clasificación solo por estado (pendiente/completada) |
| **Búsqueda Avanzada** | Solo filtros simples (estado) y ordenamiento (ICE) |
| **Notificaciones** | Sin recordatorios o alertas |
| **Exportación/Importación** | No se requiere en MVP |
| **Integración Calendario** | Fuera de scope inicial |
| **Prioridades Manuales** | Solo ICE score como ordenamiento |
| **Comentarios/Notas** | Solo descripción simple |
| **Asignaciones** | Sin equipos, un usuario único |

---

## 🏗️ Arquitectura y Flujos

### Flujo Principal: Crear Tarea

```
1. Usuario escribe descripción en input
2. Click en "Crear Tarea"
3. Validación: descripción no vacía
4. Estado UI: loading = true
5. Llamada HTTP a API IA
   - Endpoint: POST /v1/messages (OpenAI) o equivalente
   - Payload: { prompt: generado con descripción }
   - Timeout: 10 segundos
6. Respuesta: { impact, confidence, ease, razonamiento }
7. Crear objeto Task con ICE
8. Agregar a lista de tareas (setState)
9. Guardar en localStorage
10. Limpiar input
11. Estado UI: loading = false
12. Mostrar éxito (tarea aparece en lista)
```

### Flujo: Marcar Completada

```
1. Click en botón toggle en tarea
2. Actualizar estado: pendiente → completada
3. setState(tareas) con cambio
4. Guardar en localStorage
5. Actualizar UI (visual feedback)
```

### Flujo: Eliminar Tarea

```
1. Click en botón "Eliminar"
2. Confirmación: "¿Eliminar esta tarea?" (optional simple alert o modal)
3. Remover de estado
4. Guardar en localStorage
5. Actualizar UI
```

---

## 📦 Estructura de Proyecto

```
task-manager-ice/
├── src/
│   ├── components/
│   │   ├── App.jsx (componente principal)
│   │   ├── TaskForm.jsx (formulario crear)
│   │   ├── TaskList.jsx (lista de tareas)
│   │   ├── TaskCard.jsx (una tarea)
│   │   ├── FilterBar.jsx (filtros y ordenamiento)
│   │   └── Header.jsx (encabezado)
│   │
│   ├── hooks/
│   │   ├── useTasks.js (lógica de tareas + localStorage)
│   │   └── useIceCalculator.js (lógica IA)
│   │
│   ├── utils/
│   │   ├── iceApi.js (llamadas a API IA)
│   │   ├── constants.js (valores por defecto, prompts)
│   │   ├── validators.js (validaciones)
│   │   └── localStorage.js (helpers localStorage)
│   │
│   ├── App.css (estilos globales)
│   └── main.jsx (entrada)
│
├── .env.example (variables de entorno)
├── package.json
├── vite.config.js (o jsconfig.json si CRA)
└── README.md
```

---

## 🔌 Integración con API de IA

### Opciones Recomendadas

#### 1️⃣ OpenAI API (Recomendado para curso)
```javascript
// .env
VITE_OPENAI_API_KEY=sk-xxx...

// iceApi.js
const calculateICE = async (taskDescription) => {
  const response = await fetch(
    'https://api.openai.com/v1/chat/completions',
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${import.meta.env.VITE_OPENAI_API_KEY}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        model: 'gpt-3.5-turbo',
        messages: [
          { role: 'user', content: prompt }
        ],
        temperature: 0.7
      })
    }
  );
  
  const data = await response.json();
  // Parse JSON de respuesta...
  return { impact, confidence, ease };
}
```

#### 2️⃣ Google Generative AI (Gemini)
```javascript
// Llamada simple sin backend
const response = await fetch(
  `https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=${API_KEY}`,
  {
    method: 'POST',
    body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] })
  }
);
```

#### 3️⃣ Ollama (Local, sin costos)
```javascript
// Instalar Ollama localmente
const response = await fetch('http://localhost:11434/api/generate', {
  method: 'POST',
  body: JSON.stringify({
    model: 'mistral',
    prompt: prompt,
    stream: false
  })
});
```

### Manejo de Errores
- **Error de conexión:** "No se pudo conectar a IA. Verifica tu API key."
- **Timeout:** Reintentar automáticamente 1 vez
- **Rate limit:** Mostrar mensaje "Debes esperar antes de crear otra tarea"
- **Respuesta inválida:** Usar valores por defecto ICE (5, 5, 5)

---

## 💾 Estructura de Datos

### Task Object
```javascript
{
  id: "uuid-o-timestamp",
  descripcion: "Implementar autenticación con Google",
  ice: {
    impact: 9,
    confidence: 7,
    ease: 6,
    score: 7.33, // (9+7+6)/3
    razonamiento: "Alto impacto en seguridad, confianza media..."
  },
  estado: "pendiente", // o "completada"
  fechaCreacion: 1716633600000,
  fechaActualizacion: 1716633600000
}
```

### Estado Global
```javascript
// useTasks hook
{
  tareas: [Task[], ...],
  loading: boolean,
  error: string | null,
  filtroActivo: "todas" | "pendientes" | "completadas",
  ordenamiento: "ice" | "fecha"
}
```

---

## 🎨 Especificación UI/UX

### Paleta de Colores
- **Primario:** Azul (#3b82f6)
- **Completada:** Verde (#10b981)
- **Pendiente:** Gris (#6b7280)
- **Error:** Rojo (#ef4444)
- **Background:** Blanco (#ffffff) o Gris claro (#f9fafb)

### Componentes Específicos

**TaskCard Layout**
```
┌─────────────────────────────────────────┐
│ [✓] Implementar login...                │
│ Impact: 9 | Confidence: 7 | Ease: 6    │
│ Score: 7.33                             │
│ [Completar] [Eliminar]                  │
└─────────────────────────────────────────┘
```

**Tabla Alternativa**
| Descripción | Impact | Confidence | Ease | Score | Acciones |
|---|---|---|---|---|---|
| Implementar login | 9 | 7 | 6 | 7.33 | Toggle Delete |

### Estados Visuales
- **Pendiente:** Fondo blanco, texto normal
- **Completada:** Fondo gris, texto tachado
- **Loading:** Spinner + "Calculando ICE..."
- **Error:** Banner rojo con icono ⚠️

---

## 🚀 Fases de Desarrollo

### Fase 1: Fundamentos (Sprint 1)
- [ ] Setup Vite + React
- [ ] Componente App básico
- [ ] TaskForm con input
- [ ] TaskList renderizando datos mock
- [ ] Estilos CSS básicos

### Fase 2: Lógica Local (Sprint 2)
- [ ] Hook useTasks (crear, listar, eliminar, completar)
- [ ] localStorage integration
- [ ] FilterBar funcional
- [ ] Ordenamiento por ICE
- [ ] Estados UI (loading, error, vacío)

### Fase 3: Integración IA (Sprint 3)
- [ ] Crear iceApi.js con llamadas a API
- [ ] Validar API key en .env
- [ ] Manejo de errores IA
- [ ] Llamada real al crear tarea
- [ ] Mostrar ICE calculado

### Fase 4: Pulido (Sprint 4 - Opcional)
- [ ] Mejorar UX (animaciones, tooltips)
- [ ] Responsive design
- [ ] Testing básico (Jest + React Testing Library)
- [ ] Documentación README
- [ ] Deploy (Vercel, Netlify)

---

## 📊 Criterios de Aceptación

| Criterio | Descripción | Estado |
|---|---|---|
| **C1: Crear Tarea** | Usuario puede crear tarea con descripción | ✅ |
| **C2: Calcular ICE** | API IA calcula Impact, Confidence, Ease | ✅ |
| **C3: Listar Tareas** | Se muestran todas las tareas creadas | ✅ |
| **C4: Completar Tarea** | Toggle estado pendiente/completada | ✅ |
| **C5: Eliminar Tarea** | Botón elimina tarea de lista | ✅ |
| **C6: Filtros** | Mostrar todas, pendientes, completadas | ✅ |
| **C7: Ordenar** | Ordenar por ICE score descendente | ✅ |
| **C8: Persistencia Local** | localStorage salva tareas en navegador | ✅ |
| **C9: Manejo Errores** | Mensajes amigables si falla IA | ✅ |
| **C10: UI Responsive** | Funciona en desktop y mobile | ✅ |

---

## 🛠️ Stack Tecnológico

| Layer | Tecnología |
|---|---|
| **Frontend Framework** | React 18+ |
| **Build Tool** | Vite (recomendado) o Create React App |
| **Styling** | CSS Modules / Tailwind CSS (opcional) |
| **State Management** | useState + useEffect (sin Redux/Zustand) |
| **API IA** | OpenAI / Gemini / Ollama / Hugging Face |
| **Storage** | localStorage (navegador) |
| **Testing** | Jest + React Testing Library (opcional) |
| **Deploy** | Vercel / Netlify |
| **Env Variables** | .env local |

---

## 📝 Notas Importantes

### Para el Aprendizaje
1. **Enfoque en React:** Este MVP enseña hooks, estado, componentes y efectos
2. **API Integration:** Práctico consumir APIs externas desde React
3. **Manejo de Errores:** Importante capturar fallos IA gracefully
4. **UX/DX:** Feedback visual en cada acción

### Limitaciones Aceptadas
- **Sin persistencia real:** Datos en localStorage, no en servidor (educativo)
- **Sin escalabilidad multiusuario:** Diseño simple para un curso
- **Llamadas síncronas a IA:** Puede tener latencia, pero es aceptable para MVP
- **Sin validación fuerte:** Validaciones básicas, no production-grade

### Posibles Mejoras Futuras (Post-MVP)
- Backend Node.js/Express + Base de datos
- Autenticación Firebase/Auth0
- Tags y categorías
- Búsqueda full-text
- Historial de versiones ICE
- Trabajo colaborativo
- PWA (Progressive Web App)
- GraphQL en lugar de REST

---

## ✅ Checklist de Validación

- [ ] React renders sin errores
- [ ] Crear tarea + guardar en localStorage
- [ ] API IA responde con ICE válidos
- [ ] Listar, completar, eliminar funcionales
- [ ] Filtros y ordenamiento funcionan
- [ ] Manejo de errores sin crashes
- [ ] UI es responsive (mobile + desktop)
- [ ] Código limpio y comentado
- [ ] README con instrucciones setup
- [ ] Listo para demostración en clase

---

## 📚 Referencias Recomendadas

- React Docs: https://react.dev
- OpenAI API: https://platform.openai.com/docs
- Vite: https://vitejs.dev
- MDN localStorage: https://developer.mozilla.org/es/docs/Web/API/Window/localStorage

---

**Última actualización:** Mayo 2026  
**Versión:** 1.0 MVP  
**Estado:** Pronto para desarrollo
