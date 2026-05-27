<script setup lang="ts">
import AppHeader from './components/AppHeader.vue'
import TodoList from './components/TodoList.vue'
</script>

<template>
  <main class="app-shell">
    <section class="todo-card" aria-labelledby="app-title">
      <AppHeader />
      <TodoList />
    </section>
  </main>
</template>
