<template>
  <Navbar />

  <TodoForm
    @add-todo="addTodo"
  />

  <TodoFilter
    v-model="filter"
  />

  <TodoList
    :todos="filteredTodos"
    @delete="deleteTodo"
    @toggle="toggleTodo"
    @edit="editTodo"
  />

  <TodoStats
    :total="todos.length"
    :completed="completedCount"
    :remaining="remainingCount"
  />
</template>

<script setup>
import { ref, computed, watch } from "vue"

import Navbar from "../components/Navbar.vue"
import TodoForm from "../components/TodoForm.vue"
import TodoFilter from "../components/TodoFilter.vue"
import TodoList from "../components/TodoList.vue"
import TodoStats from "../components/TodoStats.vue"

const todos = ref(
  JSON.parse(
    localStorage.getItem("todos")
  ) || []
)

const filter = ref("All")

const addTodo = (todo) => {
  todos.value.unshift(todo)
}

const deleteTodo = (id) => {
  todos.value = todos.value.filter(
    item => item.id !== id
  )
}

const toggleTodo = (id) => {
  const todo = todos.value.find(
    item => item.id === id
  )

  if(todo){
    todo.completed =
      !todo.completed
  }
}

const editTodo = (data) => {
  const todo = todos.value.find(
    item => item.id === data.id
  )

  if(todo){
    todo.text = data.text
  }
}

const filteredTodos = computed(() => {

  if(filter.value==="Active"){
    return todos.value.filter(
      item => !item.completed
    )
  }

  if(filter.value==="Completed"){
    return todos.value.filter(
      item => item.completed
    )
  }

  return todos.value
})

const completedCount = computed(
  () =>
    todos.value.filter(
      item => item.completed
    ).length
)

const remainingCount = computed(
  () =>
    todos.value.length -
    completedCount.value
)

watch(
  todos,
  () => {
    localStorage.setItem(
      "todos",
      JSON.stringify(todos.value)
    )
  },
  { deep:true }
)
</script>