# My Reactive Farm — Actividad SENA

Este documento contiene:  
- El análisis técnico completo del proyecto entregado por el instructor.  
- Las respuestas al cuestionario de 10 preguntas sobre React.  
- El desarrollo y explicación de las actividades prácticas usando Git y GitHub.

---

## 1. Análisis del repositorio

### Propósito general del proyecto
"My Reactive Farm" El proyecto está diseñado para practicar:
- Componentes funcionales  
- Hooks (useState y useEffect)  
- Consumo de APIs con Axios  
- Manejo de formularios  
- Ruteo básico  
- TailwindCSS para diseño  
- Integración con MockAPI  


---

##  1.1 Estructura del proyecto

my-reactive-farm/
│
├── public/
│ └── index.html
│
├── src/
│ ├── components/
│ │ ├── AnimalCard.jsx
│ │ ├── Header.jsx
│ │ └── Loader.jsx
│ │
│ ├── pages/
│ │ ├── Home.jsx
│ │ ├── Animals.jsx
│ │ └── CreateAnimal.jsx
│ │
│ ├── api/
│ │ └── animalsApi.js
│ │
│ ├── App.jsx
│ └── main.jsx
│
├── package.json
└── tailwind.config.js

markdown
Copiar código

###  Descripción de carpetas

#### **components/**
Son piezas pequeñas y reutilizables.  
Ejemplo:  
- `AnimalCard.jsx` → tarjeta visual de cada animal  
- `Loader.jsx` → indicador de carga  
- `Header.jsx` → navegación o título  

#### **pages/**
Son vistas completas del sistema.  
Ejemplo:  
- `Animals.jsx` → lista completa de animales  
- `CreateAnimal.jsx` → formulario de creación

#### **api/**
Contiene archivos que centralizan el consumo de API (Axios).

#### **App.jsx**
Define las rutas y ensambla todas las páginas.

#### **main.jsx**
Monta la aplicación en el DOM.

---

##  1.2 Manejo del estado (useState)

El proyecto usa `useState` para manejar múltiples tipos de estado:

Ejemplos comunes:
- **loading**: controla si se muestra el loader mientras llegan los datos.  
- **animals**: guarda la lista recibida de MockAPI.  
- **typeFilter**: permite filtrar por tipo (ej. “mamífero”, “ave”).  
- **formData**: almacena valores del formulario.

Ejemplo típico:
```jsx
const [animals, setAnimals] = useState([]);
1.3 Manejo de efectos (useEffect)
useEffect se usa para:

Ejecutar código al cargar la página.

Hacer peticiones HTTP.

Actualizar el DOM.

Ejemplo en Animals.jsx:

jsx

useEffect(() => {
  getAnimals();
}, []);
Este efecto:

Se ejecuta solo al inicio.

Llama a la función que consume MockAPI.

Actualiza el estado con la respuesta.

React vuelve a renderizar la interfaz.

 1.4 Consumo de API con Axios + MockAPI
En animalsApi.js está centralizada la lógica:

js

import axios from "axios";

const API_URL = "https://mockapi.io/...";

export const getAnimals = () =>
  axios.get(API_URL);
Ventajas:

Organización del código

Reutilización de funciones

Mejor mantenimiento

El componente solo llama:

jsx

const data = await getAnimals();
 1.5 Manejo de formularios y validaciones
El formulario:

Usa estado controlado

Valida campos obligatorios

Muestra mensajes de error

Envía los datos a MockAPI

Ejemplo:

jsx

<input
  type="text"
  name="name"
  value={formData.name}
  onChange={handleChange}
/>
El estado siempre es la fuente de verdad del formulario.
 1.6 Uso de Tailwind CSS
Tailwind se usa para:

Diseño rápido con clases

Layouts responsivos

Sombras, bordes, colores, espaciados

Ejemplo:

jsx

<div className="bg-white shadow-md rounded-lg p-4">
Ventajas:

No se crean archivos CSS separados

Estilo inmediato desde HTML

