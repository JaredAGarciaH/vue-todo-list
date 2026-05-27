<script setup lang="ts">
defineProps<{
  isChecked?: boolean
}>()
</script>

<template>
  <li class="list-item" :class="{ checked: isChecked }">
    <label class="list-item__label">
      <input class="list-item__checkbox" type="checkbox" :checked="isChecked" />
      <span class="list-item__text">
        <slot />
      </span>
    </label>
  </li>
</template>
