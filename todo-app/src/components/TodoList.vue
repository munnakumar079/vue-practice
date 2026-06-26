<template>
  <div>
    <TodoItem
      v-for="todo in todos"
      :key="todo.id"
      :todo="todo"
      @delete="$emit('delete', $event)"
      @toggle="$emit('toggle', $event)"
      @edit="$emit('edit', $event)"
    />

    <div
      v-if="todos.length === 0"
      class="empty"
    >
      No Tasks Found 🚀
    </div>
  </div>
</template>

<script setup>
import TodoItem from "./TodoItem.vue"

defineProps({
  todos:Array
})

defineEmits([
  "delete",
  "toggle",
  "edit"
])
</script>

<style scoped>
.empty{
  text-align:center;
  padding:40px;
  background:white;
  border-radius:20px;
}
</style>