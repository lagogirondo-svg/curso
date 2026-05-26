# 🎯 Guía de Control de Desarrollo - Task Manager ICE

**Proyecto:** Gestor de Tareas Inteligente con Modelo ICE  
**Framework:** React 18+ con TypeScript  
**UI Library:** Material UI (MUI)  
**Metodología:** Clean Code + Atomic Design  
**Última actualización:** Mayo 2026

---

## 📋 Índice

1. [Estructura de Carpetas](#estructura-de-carpetas)
2. [Configuración Inicial](#configuración-inicial)
3. [Normas de Código](#normas-de-código)
4. [División de Componentes](#división-de-componentes)
5. [Gestión de Estado](#gestión-de-estado)
6. [Tipado TypeScript](#tipado-typescript)
7. [Patrones y Convenciones](#patrones-y-convenciones)
8. [Checklist de Desarrollo](#checklist-de-desarrollo)

---

## 📁 Estructura de Carpetas

```
task-manager-ice/
│
├── public/
│   └── index.html
│
├── src/
│   ├── main.tsx                 # Punto de entrada
│   ├── App.tsx                  # Componente raíz
│   ├── App.css                  # Estilos globales
│   │
│   ├── types/                   # 📌 Definiciones TypeScript globales
│   │   ├── index.ts            # Exports principales
│   │   ├── task.types.ts       # Tipos de tarea
│   │   ├── api.types.ts        # Tipos de respuestas IA
│   │   └── common.types.ts     # Tipos compartidos (ID, Status)
│   │
│   ├── constants/              # 📌 Valores constantes
│   │   ├── index.ts
│   │   ├── appConfig.ts        # Config general de la app
│   │   ├── prompts.ts          # Prompts para IA
│   │   ├── messages.ts         # Mensajes de error/éxito
│   │   └── theme.ts            # Temas y paleta de colores
│   │
│   ├── components/             # 📌 Componentes React
│   │   ├── atoms/              # Componentes atómicos reutilizables
│   │   │   ├── LoadingSpinner.tsx
│   │   │   ├── EmptyState.tsx
│   │   │   └── ErrorBanner.tsx
│   │   │
│   │   ├── molecules/          # Componentes compuestos
│   │   │   ├── TaskCard.tsx
│   │   │   ├── TaskForm.tsx
│   │   │   ├── FilterBar.tsx
│   │   │   └── StatsDisplay.tsx
│   │   │
│   │   ├── organisms/          # Componentes complejos (secciones)
│   │   │   ├── TaskList.tsx
│   │   │   ├── Header.tsx
│   │   │   └── MainLayout.tsx
│   │   │
│   │   └── index.ts            # Exports de componentes
│   │
│   ├── hooks/                  # 📌 Custom Hooks
│   │   ├── index.ts
│   │   ├── useTasks.ts         # Lógica tareas + localStorage
│   │   ├── useIceCalculator.ts # Lógica cálculo ICE con IA
│   │   ├── useLocalStorage.ts  # Persistencia genérica
│   │   └── useApiCall.ts       # Manejo de llamadas API
│   │
│   ├── services/               # 📌 Servicios externos
│   │   ├── index.ts
│   │   ├── iceApiService.ts    # Integración API IA (OpenAI/Gemini)
│   │   └── storageService.ts   # Operaciones localStorage
│   │
│   ├── utils/                  # 📌 Utilidades y helpers
│   │   ├── index.ts
│   │   ├── validators.ts       # Validaciones
│   │   ├── formatters.ts       # Formateo de datos
│   │   ├── idGenerator.ts      # Generador de UUIDs
│   │   ├── errorHandler.ts     # Manejo centralizado de errores
│   │   └── logger.ts           # Logging simple
│   │
│   └── styles/                 # 📌 Estilos globales (CSS/SCSS)
│       ├── theme.ts            # Tema MUI personalizado
│       ├── globals.css         # Reset y estilos base
│       └── variables.css       # Variables CSS compartidas
│
├── .env.example               # Variables de entorno (template)
├── .env.local                 # Variables de entorno (local, no incluir en git)
├── .gitignore
├── package.json
├── tsconfig.json
├── vite.config.ts
├── eslint.config.js           # Configuración ESLint
└── README.md
```

### 📌 Convenciones de Nombres

| Elemento | Convención | Ejemplo |
|---|---|---|
| **Componentes** | PascalCase | `TaskCard.tsx`, `FilterBar.tsx` |
| **Hooks** | camelCase con prefijo `use` | `useTasks.ts`, `useIceCalculator.ts` |
| **Archivos utils** | camelCase | `validators.ts`, `errorHandler.ts` |
| **Tipos/Interfaces** | PascalCase con sufijo `Type` o `Props` | `TaskType.ts`, `TaskCardProps` |
| **Constantes** | UPPER_SNAKE_CASE | `MAX_RETRIES`, `API_TIMEOUT` |
| **Variables state** | camelCase | `tasks`, `isLoading`, `filteredTasks` |
| **Eventos handler** | `handle` + AccionCapitalizada | `handleCreateTask`, `handleDeleteTask` |

---

## ⚙️ Configuración Inicial

### Paso 1: Setup del Proyecto

```bash
# Crear proyecto con Vite + React + TypeScript
npm create vite@latest task-manager-ice -- --template react-ts

# Instalar dependencias
cd task-manager-ice
npm install

# Dependencias principales
npm install @mui/material @emotion/react @emotion/styled
npm install @mui/icons-material

# Dependencias desarrollo
npm install -D eslint eslint-plugin-react eslint-plugin-react-hooks
npm install -D @types/node
```

### Paso 2: Archivo `.env.example`

```env
# API Configuration
VITE_API_PROVIDER=openai          # openai | gemini | ollama
VITE_OPENAI_API_KEY=sk_your_key_here
VITE_GOOGLE_API_KEY=your_key_here
VITE_OLLAMA_URL=http://localhost:11434

# App Configuration
VITE_APP_ENV=development          # development | production
VITE_MAX_RETRIES=2
VITE_API_TIMEOUT=10000
VITE_MAX_TASKS=100
```

### Paso 3: tsconfig.json (Path Aliases)

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@components/*": ["src/components/*"],
      "@hooks/*": ["src/hooks/*"],
      "@services/*": ["src/services/*"],
      "@utils/*": ["src/utils/*"],
      "@types/*": ["src/types/*"],
      "@constants/*": ["src/constants/*"]
    },
    "strict": true,
    "jsx": "react-jsx",
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "esModuleInterop": true
  }
}
```

---

## 📐 Normas de Código

### Clean Code Principles

#### 1️⃣ Nombres Significativos

❌ **Malo:**
```typescript
const t = (d: Task) => {
  return d.ice.s > 7;
};
```

✅ **Bueno:**
```typescript
const isHighPriorityTask = (task: Task): boolean => {
  return task.ice.score > 7;
};
```

#### 2️⃣ Funciones Pequeñas y Enfocadas

❌ **Malo:**
```typescript
// Hace 5 cosas
const handleTaskCreation = async () => {
  const desc = input.value;
  if (!desc) alert("Error");
  const iceData = await getICE(desc);
  const task = { id: uuid(), ...iceData };
  setTasks([...tasks, task]);
  localStorage.setItem("tasks", JSON.stringify(tasks));
  setInput("");
  showSuccessMessage();
};
```

✅ **Bueno:**
```typescript
const handleCreateTask = async () => {
  const description = inputValue.trim();
  
  if (!isValidTaskDescription(description)) {
    showError(MESSAGES.EMPTY_TASK);
    return;
  }
  
  await createAndAddTask(description);
  resetForm();
};
```

#### 3️⃣ DRY (Don't Repeat Yourself)

✅ Usa hooks para lógica compartida:
```typescript
// hooks/useIceCalculator.ts
export const useIceCalculator = () => {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  const calculateICE = async (description: string): Promise<ICEScore> => {
    // lógica centralizada
  };
  
  return { calculateICE, isLoading, error };
};
```

#### 4️⃣ Manejo de Errores Explícito

✅ **Patrón recomendado:**
```typescript
const handleAsyncOperation = async () => {
  try {
    setIsLoading(true);
    setError(null);
    
    const result = await fetchData();
    processResult(result);
    
  } catch (err) {
    const errorMessage = formatError(err);
    setError(errorMessage);
    logger.error('Operation failed:', err);
  } finally {
    setIsLoading(false);
  }
};
```

#### 5️⃣ Comentarios Significativos

❌ **Innecesario:**
```typescript
// Suma 1 a count
count++;
```

✅ **Necesario (para lógica compleja):**
```typescript
// Calcula el score promedio normalizado (1-10)
// Razón: ICE puede tener valores decimales, necesitamos normalizar
const normalizedScore = Math.round(iceScore * 10) / 10;
```

---

## 🧩 División de Componentes

### Arquitectura Atómica

Seguimos **Atomic Design** (Atoms → Molecules → Organisms):

#### 📦 Atoms (Componentes Base)

Componentes simples, reutilizables, sin lógica.

```typescript
// components/atoms/LoadingSpinner.tsx
import React from 'react';
import { CircularProgress, Box } from '@mui/material';

interface LoadingSpinnerProps {
  size?: number;
  message?: string;
}

export const LoadingSpinner: React.FC<LoadingSpinnerProps> = ({
  size = 40,
  message = 'Cargando...'
}) => (
  <Box display="flex" flexDirection="column" alignItems="center" p={3}>
    <CircularProgress size={size} />
    {message && <p style={{ marginTop: '1rem' }}>{message}</p>}
  </Box>
);
```

```typescript
// components/atoms/EmptyState.tsx
import React from 'react';
import { Box, Typography } from '@mui/material';
import TaskAltIcon from '@mui/icons-material/TaskAlt';

interface EmptyStateProps {
  title: string;
  description?: string;
  icon?: React.ReactNode;
}

export const EmptyState: React.FC<EmptyStateProps> = ({
  title,
  description,
  icon = <TaskAltIcon sx={{ fontSize: 60, color: '#ccc' }} />
}) => (
  <Box textAlign="center" py={5}>
    {icon}
    <Typography variant="h6" color="textSecondary" mt={2}>
      {title}
    </Typography>
    {description && (
      <Typography variant="body2" color="textSecondary" mt={1}>
        {description}
      </Typography>
    )}
  </Box>
);
```

#### 🔧 Molecules (Componentes Compuestos)

Combinan atoms, contienen algo de lógica.

```typescript
// components/molecules/TaskCard.tsx
import React from 'react';
import {
  Card,
  CardContent,
  CardActions,
  Typography,
  Box,
  IconButton,
  Chip
} from '@mui/material';
import DeleteIcon from '@mui/icons-material/Delete';
import CheckCircleIcon from '@mui/icons-material/CheckCircle';
import { Task, TaskStatus } from '@types/task.types';

interface TaskCardProps {
  task: Task;
  onToggleStatus: (taskId: string) => void;
  onDelete: (taskId: string) => void;
}

export const TaskCard: React.FC<TaskCardProps> = ({
  task,
  onToggleStatus,
  onDelete
}) => {
  const isCompleted = task.estado === 'completada';
  
  return (
    <Card
      sx={{
        mb: 2,
        opacity: isCompleted ? 0.6 : 1,
        transition: 'all 0.3s ease'
      }}
    >
      <CardContent>
        <Typography
          variant="body1"
          sx={{
            textDecoration: isCompleted ? 'line-through' : 'none',
            color: isCompleted ? '#999' : 'inherit'
          }}
        >
          {task.descripcion}
        </Typography>
        
        <Box display="flex" gap={1} mt={2}>
          <Chip label={`Impact: ${task.ice.impact}`} size="small" />
          <Chip label={`Confidence: ${task.ice.confidence}`} size="small" />
          <Chip label={`Ease: ${task.ice.ease}`} size="small" />
          <Chip
            label={`Score: ${task.ice.score.toFixed(2)}`}
            size="small"
            color="primary"
            variant="outlined"
          />
        </Box>
      </CardContent>
      
      <CardActions>
        <IconButton
          size="small"
          onClick={() => onToggleStatus(task.id)}
          title={isCompleted ? 'Marcar como pendiente' : 'Marcar como completada'}
        >
          <CheckCircleIcon
            color={isCompleted ? 'success' : 'inherit'}
          />
        </IconButton>
        <IconButton
          size="small"
          color="error"
          onClick={() => onDelete(task.id)}
        >
          <DeleteIcon />
        </IconButton>
      </CardActions>
    </Card>
  );
};
```

```typescript
// components/molecules/TaskForm.tsx
import React, { useState } from 'react';
import { Box, TextField, Button } from '@mui/material';
import { MESSAGES } from '@constants/messages';

interface TaskFormProps {
  onSubmit: (description: string) => Promise<void>;
  isLoading?: boolean;
}

export const TaskForm: React.FC<TaskFormProps> = ({
  onSubmit,
  isLoading = false
}) => {
  const [inputValue, setInputValue] = useState('');
  const [isSubmitting, setIsSubmitting] = useState(false);
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!inputValue.trim()) {
      alert(MESSAGES.EMPTY_TASK);
      return;
    }
    
    try {
      setIsSubmitting(true);
      await onSubmit(inputValue.trim());
      setInputValue('');
    } catch (error) {
      console.error('Error creating task:', error);
    } finally {
      setIsSubmitting(false);
    }
  };
  
  return (
    <Box component="form" onSubmit={handleSubmit} sx={{ mb: 3 }}>
      <Box display="flex" gap={1}>
        <TextField
          fullWidth
          size="small"
          placeholder="Describe tu tarea..."
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          disabled={isLoading || isSubmitting}
        />
        <Button
          variant="contained"
          type="submit"
          disabled={isLoading || isSubmitting || !inputValue.trim()}
        >
          {isSubmitting ? 'Creando...' : 'Crear Tarea'}
        </Button>
      </Box>
    </Box>
  );
};
```

#### 🏢 Organisms (Componentes de Sección)

Combinan molecules, manejan lógica de negocio.

```typescript
// components/organisms/TaskList.tsx
import React, { useMemo } from 'react';
import { Container, Box } from '@mui/material';
import { TaskCard } from '@components/molecules/TaskCard';
import { EmptyState, LoadingSpinner } from '@components/atoms';
import { Task, TaskStatus } from '@types/task.types';

interface TaskListProps {
  tasks: Task[];
  filter: 'todas' | 'pendientes' | 'completadas';
  sortBy: 'ice' | 'fecha';
  isLoading: boolean;
  onToggleStatus: (taskId: string) => void;
  onDeleteTask: (taskId: string) => void;
}

export const TaskList: React.FC<TaskListProps> = ({
  tasks,
  filter,
  sortBy,
  isLoading,
  onToggleStatus,
  onDeleteTask
}) => {
  // Filtrar tareas
  const filteredTasks = useMemo(() => {
    return tasks.filter(task => {
      if (filter === 'pendientes') return task.estado === 'pendiente';
      if (filter === 'completadas') return task.estado === 'completada';
      return true;
    });
  }, [tasks, filter]);
  
  // Ordenar tareas
  const sortedTasks = useMemo(() => {
    const sorted = [...filteredTasks];
    
    if (sortBy === 'ice') {
      sorted.sort((a, b) => b.ice.score - a.ice.score);
    } else if (sortBy === 'fecha') {
      sorted.sort((a, b) => b.fechaCreacion - a.fechaCreacion);
    }
    
    return sorted;
  }, [filteredTasks, sortBy]);
  
  if (isLoading) {
    return <LoadingSpinner message="Cargando tareas..." />;
  }
  
  if (sortedTasks.length === 0) {
    return (
      <EmptyState
        title="No hay tareas"
        description="Crea tu primera tarea para comenzar"
      />
    );
  }
  
  return (
    <Box>
      {sortedTasks.map(task => (
        <TaskCard
          key={task.id}
          task={task}
          onToggleStatus={onToggleStatus}
          onDelete={onDeleteTask}
        />
      ))}
    </Box>
  );
};
```

---

## 🔄 Gestión de Estado

### Estrategia: Hooks Locales + Context (Sin Redux)

**Ventaja:** Simplicidad, menos librerías. **Adecuado para MVP.**

#### 1️⃣ Hook Principal: `useTasks.ts`

```typescript
// hooks/useTasks.ts
import { useState, useEffect, useCallback } from 'react';
import { Task, TaskStatus } from '@types/task.types';
import { useIceCalculator } from './useIceCalculator';
import { useLocalStorage } from './useLocalStorage';
import { generateId } from '@utils/idGenerator';

export const useTasks = () => {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  const { calculateICE } = useIceCalculator();
  const { loadFromStorage, saveToStorage } = useLocalStorage();
  
  // Cargar tareas al iniciar
  useEffect(() => {
    const savedTasks = loadFromStorage('tasks', []);
    setTasks(savedTasks);
  }, []);
  
  // Guardar en localStorage cuando cambien
  useEffect(() => {
    saveToStorage('tasks', tasks);
  }, [tasks]);
  
  // Crear tarea
  const createTask = useCallback(
    async (description: string) => {
      try {
        setIsLoading(true);
        setError(null);
        
        // Calcular ICE con IA
        const ice = await calculateICE(description);
        
        // Crear objeto tarea
        const newTask: Task = {
          id: generateId(),
          descripcion: description,
          ice,
          estado: 'pendiente',
          fechaCreacion: Date.now(),
          fechaActualizacion: Date.now()
        };
        
        setTasks(prev => [newTask, ...prev]);
        return newTask;
        
      } catch (err) {
        const errorMsg = err instanceof Error ? err.message : 'Error desconocido';
        setError(errorMsg);
        throw err;
      } finally {
        setIsLoading(false);
      }
    },
    [calculateICE]
  );
  
  // Cambiar estado tarea
  const toggleTaskStatus = useCallback((taskId: string) => {
    setTasks(prev =>
      prev.map(task =>
        task.id === taskId
          ? {
              ...task,
              estado: task.estado === 'pendiente' ? 'completada' : 'pendiente',
              fechaActualizacion: Date.now()
            }
          : task
      )
    );
  }, []);
  
  // Eliminar tarea
  const deleteTask = useCallback((taskId: string) => {
    if (!window.confirm('¿Eliminar esta tarea?')) return;
    
    setTasks(prev => prev.filter(task => task.id !== taskId));
  }, []);
  
  return {
    tasks,
    isLoading,
    error,
    createTask,
    toggleTaskStatus,
    deleteTask,
    clearError: () => setError(null)
  };
};
```

#### 2️⃣ Hook IA: `useIceCalculator.ts`

```typescript
// hooks/useIceCalculator.ts
import { useState, useCallback } from 'react';
import { ICEScore } from '@types/api.types';
import { iceApiService } from '@services/iceApiService';
import { logger } from '@utils/logger';

export const useIceCalculator = () => {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  const calculateICE = useCallback(
    async (taskDescription: string): Promise<ICEScore> => {
      try {
        setIsLoading(true);
        setError(null);
        
        const ice = await iceApiService.calculateICE(taskDescription);
        return ice;
        
      } catch (err) {
        const errorMsg = err instanceof Error ? err.message : 'Error en IA';
        setError(errorMsg);
        logger.error('ICE calculation failed:', err);
        
        // Retornar valores por defecto si falla
        return { impact: 5, confidence: 5, ease: 5, score: 5 };
        
      } finally {
        setIsLoading(false);
      }
    },
    []
  );
  
  return { calculateICE, isLoading, error };
};
```

#### 3️⃣ Hook Storage: `useLocalStorage.ts`

```typescript
// hooks/useLocalStorage.ts
export const useLocalStorage = () => {
  const loadFromStorage = <T>(key: string, defaultValue: T): T => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : defaultValue;
    } catch (error) {
      console.error(`Error loading from storage (${key}):`, error);
      return defaultValue;
    }
  };
  
  const saveToStorage = <T>(key: string, value: T): void => {
    try {
      localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error(`Error saving to storage (${key}):`, error);
    }
  };
  
  return { loadFromStorage, saveToStorage };
};
```

---

## 🏷️ Tipado TypeScript

### Tipos Principales

#### Task Types

```typescript
// types/task.types.ts
export type TaskStatus = 'pendiente' | 'completada';

export interface ICEScore {
  impact: number;           // 1-10
  confidence: number;       // 1-10
  ease: number;            // 1-10
  score: number;           // Promedio: (I+C+E)/3
  razonamiento?: string;   // Explicación de IA
}

export interface Task {
  id: string;
  descripcion: string;
  ice: ICEScore;
  estado: TaskStatus;
  fechaCreacion: number;    // timestamp
  fechaActualizacion: number;
}

export interface TaskFormData {
  descripcion: string;
}

export interface FilterOptions {
  status: 'todas' | 'pendientes' | 'completadas';
  sortBy: 'ice' | 'fecha';
}
```

#### API Types

```typescript
// types/api.types.ts
export interface ApiResponse<T> {
  success: boolean;
  data?: T;
  error?: string;
  timestamp: number;
}

export interface AIProvider {
  name: 'openai' | 'gemini' | 'ollama';
  endpoint: string;
  headers: Record<string, string>;
}

export interface AIRequest {
  model: string;
  prompt: string;
  temperature?: number;
  maxTokens?: number;
}

export interface AIResponse {
  content: string;
  usage?: {
    promptTokens: number;
    completionTokens: number;
  };
}
```

#### Component Props Types

```typescript
// types/props.types.ts
export interface BaseComponentProps {
  className?: string;
  testId?: string;
}

export interface TaskCardProps extends BaseComponentProps {
  task: Task;
  onToggleStatus: (taskId: string) => void;
  onDelete: (taskId: string) => void;
}

export interface TaskFormProps extends BaseComponentProps {
  onSubmit: (description: string) => Promise<void>;
  isLoading?: boolean;
}

export interface FilterBarProps extends BaseComponentProps {
  onFilterChange: (filter: FilterOptions) => void;
  currentFilter: FilterOptions;
  stats: { total: number; pending: number; completed: number };
}
```

---

## 🎯 Patrones y Convenciones

### 1. Manejo de Errores Centralizado

```typescript
// utils/errorHandler.ts
export class AppError extends Error {
  constructor(
    public code: string,
    public message: string,
    public originalError?: Error
  ) {
    super(message);
    this.name = 'AppError';
  }
}

export const handleError = (error: unknown): AppError => {
  if (error instanceof AppError) {
    return error;
  }
  
  if (error instanceof Error) {
    return new AppError('UNKNOWN_ERROR', error.message, error);
  }
  
  return new AppError('UNKNOWN_ERROR', 'Error desconocido');
};

export const getErrorMessage = (error: AppError): string => {
  const errorMessages: Record<string, string> = {
    'API_ERROR': 'Error conectando con IA. Intenta nuevamente.',
    'INVALID_INPUT': 'Descripción inválida. Verifica e intenta de nuevo.',
    'STORAGE_ERROR': 'Error guardando datos. Intenta recargar la página.',
    'TIMEOUT': 'La solicitud tardó demasiado. Intenta nuevamente.',
    'UNKNOWN_ERROR': 'Algo salió mal. Por favor intenta de nuevo.'
  };
  
  return errorMessages[error.code] || error.message;
};
```

### 2. Logger Simple

```typescript
// utils/logger.ts
enum LogLevel {
  ERROR = 'error',
  WARN = 'warn',
  INFO = 'info',
  DEBUG = 'debug'
}

export const logger = {
  error: (message: string, data?: any) => {
    console.error(`[ERROR] ${message}`, data);
  },
  
  warn: (message: string, data?: any) => {
    console.warn(`[WARN] ${message}`, data);
  },
  
  info: (message: string, data?: any) => {
    console.log(`[INFO] ${message}`, data);
  },
  
  debug: (message: string, data?: any) => {
    if (import.meta.env.MODE === 'development') {
      console.debug(`[DEBUG] ${message}`, data);
    }
  }
};
```

### 3. Validadores

```typescript
// utils/validators.ts
export const isValidTaskDescription = (description: string): boolean => {
  if (!description) return false;
  const trimmed = description.trim();
  return trimmed.length >= 5 && trimmed.length <= 500;
};

export const isValidICEScore = (value: number): boolean => {
  return Number.isInteger(value) && value >= 1 && value <= 10;
};

export const validateTask = (task: any): boolean => {
  return (
    task.id &&
    task.descripcion &&
    task.ice &&
    isValidICEScore(task.ice.impact) &&
    isValidICEScore(task.ice.confidence) &&
    isValidICEScore(task.ice.ease) &&
    ['pendiente', 'completada'].includes(task.estado)
  );
};
```

### 4. Formatters

```typescript
// utils/formatters.ts
export const formatTaskScore = (score: number): string => {
  return score.toFixed(2);
};

export const formatDate = (timestamp: number): string => {
  return new Date(timestamp).toLocaleDateString('es-ES', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  });
};

export const capitalizeFirstLetter = (text: string): string => {
  return text.charAt(0).toUpperCase() + text.slice(1);
};
```

### 5. Constantes

```typescript
// constants/appConfig.ts
export const APP_CONFIG = {
  MAX_TASKS: 100,
  MAX_DESCRIPTION_LENGTH: 500,
  MIN_DESCRIPTION_LENGTH: 5,
  API_TIMEOUT: 10000,
  MAX_RETRIES: 2,
  STORAGE_KEY_PREFIX: 'task_manager_'
} as const;

// constants/prompts.ts
export const ICE_PROMPT = (description: string) => `
Analiza la siguiente descripción de tarea y proporciona una puntuación ICE:

TAREA: "${description}"

IMPACTO (1-10): ¿Cuánto impacto tendrá completar esta tarea?
CONFIANZA (1-10): ¿Qué tan confiado estás en poder completarla?
FACILIDAD (1-10): ¿Qué tan fácil es completarla?

Responde SOLO en JSON (sin markdown):
{
  "impact": <número>,
  "confidence": <número>,
  "ease": <número>,
  "razonamiento": "<explicación breve>"
}
`;

// constants/messages.ts
export const MESSAGES = {
  EMPTY_TASK: 'Por favor ingresa una descripción de tarea',
  TASK_CREATED: 'Tarea creada exitosamente',
  TASK_DELETED: 'Tarea eliminada',
  ERROR_CREATING_TASK: 'Error al crear la tarea',
  ERROR_API: 'Error conectando con IA',
  NO_TASKS: 'No hay tareas aún'
} as const;
```

---

## 🚀 Integración API IA (Material UI + TypeScript)

### Servicio IA Centralizado

```typescript
// services/iceApiService.ts
import { ICEScore } from '@types/api.types';
import { ICE_PROMPT } from '@constants/prompts';
import { logger } from '@utils/logger';

export const iceApiService = {
  calculateICE: async (description: string): Promise<ICEScore> => {
    const apiKey = import.meta.env.VITE_OPENAI_API_KEY;
    const provider = import.meta.env.VITE_API_PROVIDER || 'openai';
    
    if (!apiKey) {
      throw new Error('API key no configurada');
    }
    
    try {
      const response = await fetch(
        'https://api.openai.com/v1/chat/completions',
        {
          method: 'POST',
          headers: {
            'Authorization': `Bearer ${apiKey}`,
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            model: 'gpt-3.5-turbo',
            messages: [
              { role: 'user', content: ICE_PROMPT(description) }
            ],
            temperature: 0.7,
            max_tokens: 200
          })
        }
      );
      
      if (!response.ok) {
        throw new Error(`API error: ${response.status}`);
      }
      
      const data = await response.json();
      const content = data.choices[0].message.content;
      
      // Parsear JSON de la respuesta
      const jsonMatch = content.match(/\{[\s\S]*\}/);
      if (!jsonMatch) {
        throw new Error('Respuesta inválida de IA');
      }
      
      const parsed = JSON.parse(jsonMatch[0]);
      
      // Validar valores
      const ice: ICEScore = {
        impact: Math.min(10, Math.max(1, parsed.impact || 5)),
        confidence: Math.min(10, Math.max(1, parsed.confidence || 5)),
        ease: Math.min(10, Math.max(1, parsed.ease || 5)),
        razonamiento: parsed.razonamiento || ''
      };
      
      // Calcular score
      ice.score = (ice.impact + ice.confidence + ice.ease) / 3;
      
      logger.debug('ICE calculated:', ice);
      return ice;
      
    } catch (error) {
      logger.error('ICE calculation error:', error);
      throw error;
    }
  }
};
```

---

## ✅ Checklist de Desarrollo

### Fase 1: Setup y Estructura (Sprint 1)

- [ ] Proyecto Vite + React + TypeScript creado
- [ ] Dependencias instaladas (MUI, etc.)
- [ ] Estructura de carpetas creada según documento
- [ ] ESLint configurado
- [ ] Path aliases en `tsconfig.json`
- [ ] `.env.example` creado
- [ ] README.md básico creado

### Fase 2: Componentes Base (Sprint 2)

- [ ] Componentes atoms creados (LoadingSpinner, EmptyState, ErrorBanner)
- [ ] TaskCard molecule completada
- [ ] TaskForm molecule completada
- [ ] FilterBar molecule completada
- [ ] TaskList organism completada
- [ ] Header organism completado
- [ ] MainLayout organism completado
- [ ] Todos los componentes tipados con TypeScript

### Fase 3: Lógica y Hooks (Sprint 3)

- [ ] `useTasks` hook implementado
- [ ] `useIceCalculator` hook implementado
- [ ] `useLocalStorage` hook implementado
- [ ] localStorage persistence funcional
- [ ] Validadores implementados
- [ ] Formatters implementados
- [ ] Logger implementado
- [ ] Error handler implementado

### Fase 4: Integración IA (Sprint 4)

- [ ] `iceApiService` implementado
- [ ] API key en `.env.local`
- [ ] Flujo crear tarea + calcular ICE funcional
- [ ] Manejo de errores API
- [ ] Reintentos en caso de timeout
- [ ] Loading states funcionan
- [ ] Respuesta JSON parseada correctamente

### Fase 5: Funcionalidades Completas (Sprint 5)

- [ ] CRUD completo (Create, Read, Update, Delete)
- [ ] Filtros funcionan (todas, pendientes, completadas)
- [ ] Ordenamiento por ICE y fecha
- [ ] Toggle estado tarea
- [ ] Eliminar tarea con confirmación
- [ ] Estadísticas mostradas (total, pendientes, completadas)

### Fase 6: Pulido y Validación (Sprint 6)

- [ ] UI responsive (mobile + desktop)
- [ ] Material Design consistente
- [ ] Mensajes de error amigables
- [ ] Loading states en todos lados
- [ ] Animaciones suaves
- [ ] Código comentado y limpio
- [ ] Sin console errors/warnings
- [ ] README.md completo con instrucciones

### Fase 7: Deploy (Sprint 7)

- [ ] Build producción sin errores (`npm run build`)
- [ ] Desplegado en Vercel/Netlify
- [ ] URL funcional y compartible
- [ ] Testing básico en producción
- [ ] Documentación actualizada

---

## 📦 Librerías Permitidas (Minimal Stack)

| Librería | Versión | Uso |
|---|---|---|
| React | 18+ | Framework |
| TypeScript | 5+ | Lenguaje |
| Material UI | 5+ | Componentes UI |
| Emotion | 11+ | CSS-in-JS (dependencia MUI) |
| Vite | Latest | Build tool |
| ESLint | Latest | Linting |

**Restricciones:**
- ❌ NO Redux, Zustand, Jotai (usar hooks locales)
- ❌ NO Form libraries (validación manual)
- ❌ NO Fetch libraries (usar fetch nativo)
- ❌ NO Testing en MVP (solo verificación manual)

---

## 📚 Recursos y Referencias

- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [Material UI Documentation](https://mui.com/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Clean Code by Robert Martin](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)
- [Atomic Design Methodology](https://atomicdesign.bradfrost.com/)

---

## 🔗 Documentos Relacionados

- [ALCANCE_MVP_TASK_MANAGER_ICE.md](./ALCANCE_MVP_TASK_MANAGER_ICE.md) - Especificación funcional del MVP
- [README.md](#) - Instrucciones de setup (a crear)

---

**Última actualización:** Mayo 2026  
**Versión:** 1.0  
**Estado:** Listo para desarrollo

---

### ⚡ Quick Start

```bash
# 1. Crear proyecto
npm create vite@latest task-manager-ice -- --template react-ts
cd task-manager-ice

# 2. Instalar dependencias
npm install
npm install @mui/material @emotion/react @emotion/styled @mui/icons-material

# 3. Crear variables de entorno
cp .env.example .env.local
# Editar .env.local con tu API key

# 4. Iniciar desarrollo
npm run dev

# 5. Desarrollar según checklist anterior
```

