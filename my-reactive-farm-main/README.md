# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## 2. Cuestionario de React (10 preguntas)

### 1. ¿Qué es React?  
Una biblioteca de JavaScript para crear interfaces mediante componentes.

### 2. ¿Qué es un componente?  
Una unidad independiente que devuelve una parte visual de la interfaz.

### 3. ¿Qué son las props?  
Datos que un componente padre envía a un componente hijo.

### 4. ¿Qué es el estado (state)?  
Valores internos del componente que pueden cambiar con el tiempo.

### 5. ¿Qué es el Virtual DOM?  
Copia ligera del DOM real que React usa para actualizar solo lo necesario.

### 6. ¿Qué es un hook?  
Funciones especiales que permiten usar características como estado y efectos.

### 7. ¿Para qué sirve useState()?  
Para crear y actualizar el estado interno de un componente.

### 8. ¿Para qué sirve useEffect()?  
Para ejecutar efectos secundarios como llamadas a APIs o temporizadores.

### 9. ¿Qué es JSX?  
Una sintaxis que mezcla HTML con JavaScript para crear interfaces dinámicas.

### 10. ¿Por qué React prefiere componentes funcionales?  
Porque son más simples, rápidos y funcionan con hooks.

---

## 3. Actividades prácticas con Git

### Actividad 1 — Crear repositorio y primer commit
1. `git init`  
2. `git status`  
3. `git add .`  
4. `git commit -m "Primer commit"`  
5. `git remote add origin <url>`  
6. `git push -u origin main`

### Actividad 2 — Uso de ramas
1. Crear rama: `git branch desarrollo`  
2. Cambiar de rama: `git checkout desarrollo`  
3. Realizar cambios y commits  
4. Volver a main: `git checkout main`  
5. Fusionar: `git merge desarrollo`

###  Actividad 3 — Resolver conflictos
1. Git detecta conflicto al hacer merge  
2. Abrir el archivo y corregir manualmente  
3. `git add <archivo>`  
4. `git commit` para finalizar el merge

---