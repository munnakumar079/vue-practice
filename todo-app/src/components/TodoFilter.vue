<template>
  <div class="filters">
    <button
      v-for="item in filters"
      :key="item"
      :class="{ active: modelValue === item }"
      @click="$emit('update:modelValue', item)"
    >
      {{ item }}
    </button>
  </div>
</template>

<script setup>
defineProps({
  modelValue: String
})

const filters = ["All", "Active", "Completed"]
</script>

<style scoped>
.filters{
  display:flex;
  gap:12px;
  flex-wrap:wrap;
  margin-bottom:20px;
}

button{
  border:none;
  cursor:pointer;
  padding:10px 20px;
  border-radius:12px;
  background:#fff;
  font-weight:600;
}

.active{
  background:#6366f1;
  color:white;
}
</style>