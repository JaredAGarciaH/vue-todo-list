# Vue Todo List

Aplicación Todo List creada con Vue.js 3, Vite y TypeScript. Está basada en el ejercicio Todo List App del libro *Building Real-World Web Applications with Vue.js 3* de Joran Quinten.

## Tecnologías utilizadas

- Vue.js 3
- Vite
- TypeScript
- Composition API con `<script setup lang="ts">`
- localStorage
- CSS básico

## Instalación

```bash
npm install
```

## Ejecución

```bash
npm run dev
```

## Componentes

- `App.vue`: compone la aplicación usando el encabezado y la lista de tareas.
- `AppHeader.vue`: muestra el título "✅ To do" y el subtítulo del libro.
- `TodoList.vue`: contiene la lista inicial, ordena las tareas, actualiza su estado y lo guarda en `localStorage`.
- `ListItem.vue`: muestra cada tarea con su checkbox y aplica el estilo tachado cuando está completada.

## Autor

Jared Alejandro Garcia Hoyos
