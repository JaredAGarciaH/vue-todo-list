<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import ListItem from './ListItem.vue'

const storageKey = 'vue-todo-list-items'

type Item = {
  title: string
  checked?: boolean
}

const defaultItems: Item[] = [
  { title: 'Make a todo list app' },
  { title: 'Predict the weather' },
  { title: 'Read some comics' },
  { title: "Let's get cooking" },
  { title: 'Pump some iron' },
  { title: 'Track my expenses' },
  { title: 'Organise a game night' },
  { title: 'Learn a new language' },
  { title: 'Publish my work' },
]

const listItems = ref<Item[]>([])

const sortedList = computed(() => {
  return [...listItems.value].sort((firstItem, secondItem) => {
    return Number(Boolean(firstItem.checked)) - Number(Boolean(secondItem.checked))
  })
})

function setToStorage(items: Item[]): void {
  localStorage.setItem(storageKey, JSON.stringify(items))
}

function getFromStorage(): Item[] {
  const storedItems = localStorage.getItem(storageKey)

  if (!storedItems) {
    return []
  }

  try {
    const parsedItems = JSON.parse(storedItems) as Item[]
    return Array.isArray(parsedItems) ? parsedItems : []
  } catch {
    return []
  }
}

function initListItems(): void {
  const storedItems = getFromStorage()
  listItems.value = storedItems.length > 0 ? storedItems : [...defaultItems]
  setToStorage(listItems.value)
}

function updateItem(item: Item): void {
  const listItem = findItemInList(item)

  if (listItem) {
    listItem.checked = item.checked
    setToStorage(listItems.value)
  }
}

function findItemInList(item: Item): Item | undefined {
  return listItems.value.find((listItem) => listItem.title === item.title)
}

function toggleItemChecked(item: Item): void {
  const updatedItem = {
    ...item,
    checked: !item.checked,
  }

  updateItem(updatedItem)
}

onMounted(() => {
  initListItems()
})
</script>

<template>
  <ul class="todo-list" aria-label="Todo list">
    <ListItem
      v-for="item in sortedList"
      :key="item.title"
      :is-checked="item.checked"
      @click.prevent="toggleItemChecked(item)"
    >
      {{ item.title }}
    </ListItem>
  </ul>
</template>
