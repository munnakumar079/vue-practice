<template>
  <div class="todo-item">
    <div class="left">
      <input
        type="checkbox"
        :checked="todo.completed"
        @change="$emit('toggle', todo.id)"
      />

      <span
        v-if="!editing"
        :class="{ completed: todo.completed }"
      >
        {{ todo.text }}
      </span>

      <input
        v-else
        v-model="editedText"
        @keyup.enter="saveEdit"
      />
    </div>

    <div class="actions">
      <button
        v-if="!editing"
        @click="editing=true"
      >
        ✏️
      </button>

      <button
        v-if="editing"
        @click="saveEdit"
      >
        💾
      </button>

      <button
        @click="$emit('delete', todo.id)"
      >
        🗑️
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"

const props = defineProps({
  todo:Object
})

const emit = defineEmits([
  "delete",
  "toggle",
  "edit"
])

const editing = ref(false)
const editedText = ref(props.todo.text)

const saveEdit = () => {
  emit("edit", {
    id: props.todo.id,
    text: editedText.value
  })

  editing.value = false
}
</script>

<style scoped>
.todo-item{
  background:white;
  padding:18px;
  border-radius:16px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:12px;
}

.left{
  display:flex;
  align-items:center;
  gap:12px;
}

.completed{
  text-decoration:line-through;
  color:#9ca3af;
}

.actions{
  display:flex;
  gap:10px;
}

.actions button{
  border:none;
  cursor:pointer;
  background:#f3f4f6;
  padding:8px 12px;
  border-radius:10px;
}
</style>