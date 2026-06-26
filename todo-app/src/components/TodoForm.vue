<template>
  <div class="todo-form-card">
    <div class="form-header">
      <h2>Add New Task</h2>
      <p>Stay organized and productive</p>
    </div>

    <form @submit.prevent="addTodo">
      <div class="input-wrapper">
        <span class="input-icon">📝</span>

        <input
          v-model.trim="todoText"
          type="text"
          placeholder="Enter your task..."
          @keyup.enter="addTodo"
        />
      </div>

      <p
        v-if="error"
        class="error-text"
      >
        ⚠️ {{ error }}
      </p>

      <button
        type="submit"
        class="add-btn"
      >
        <span>➕</span>
        Add Task
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref } from "vue";

const emit = defineEmits(["add-todo"]);

const todoText = ref("");
const error = ref("");

const addTodo = () => {
  error.value = "";

  if (!todoText.value) {
    error.value = "Task cannot be empty";
    return;
  }

  emit("add-todo", {
    id: Date.now(),
    text: todoText.value,
    completed: false,
  });

  todoText.value = "";
};
</script>

<style scoped>
.todo-form-card {
  background: rgba(255,255,255,0.85);
  backdrop-filter: blur(20px);

  border-radius: 24px;
  padding: 28px;

  box-shadow:
    0 10px 30px rgba(0,0,0,0.08);

  margin-bottom: 24px;
}

.form-header {
  margin-bottom: 20px;
}

.form-header h2 {
  font-size: 24px;
  margin-bottom: 6px;
}

.form-header p {
  color: #6b7280;
  font-size: 14px;
}

.input-wrapper {
  position: relative;
}

.input-icon {
  position: absolute;
  left: 18px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 18px;
}

.input-wrapper input {
  width: 100%;
  height: 58px;

  padding-left: 52px;
  padding-right: 20px;

  border: 2px solid #e5e7eb;
  border-radius: 16px;

  outline: none;
  font-size: 16px;

  transition: all 0.3s ease;
}

.input-wrapper input:focus {
  border-color: #6366f1;

  box-shadow:
    0 0 0 4px rgba(99,102,241,0.15);
}

.error-text {
  color: #dc2626;
  margin-top: 10px;
  font-size: 14px;
}

.add-btn {
  margin-top: 18px;

  width: 100%;
  height: 56px;

  border: none;
  border-radius: 16px;

  cursor: pointer;

  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;

  font-size: 16px;
  font-weight: 600;

  color: white;

  background: linear-gradient(
    135deg,
    #6366f1,
    #8b5cf6
  );

  transition: 0.3s;
}

.add-btn:hover {
  transform: translateY(-2px);

  box-shadow:
    0 12px 25px rgba(99,102,241,0.35);
}

.add-btn:active {
  transform: scale(0.98);
}

@media (max-width: 768px) {
  .todo-form-card {
    padding: 20px;
  }

  .form-header h2 {
    font-size: 20px;
  }

  .input-wrapper input {
    height: 52px;
    font-size: 15px;
  }

  .add-btn {
    height: 52px;
  }
}
</style>