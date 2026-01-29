<script setup lang="ts">
import type { Id } from '../../convex/_generated/dataModel'
import { useConvexMutation, useConvexQuery } from 'convex-vue'

import { ref } from 'vue'
import { api } from '../../convex/_generated/api'
import TaskListItem from './TaskListItem.vue'

const props = defineProps<{
  isSync?: boolean
}>()
const { data, error, isPending, suspense } = useConvexQuery(api.tasks.get, {})

if (props.isSync) {
  await suspense()
}
const newTask = ref('')
const { isPending: isNewTaskLoading, mutate: addTask } = useConvexMutation(api.tasks.add, {
  optimisticUpdate(ctx, { text }) {
    const current = ctx.getQuery(api.tasks.get, {})
    if (!current)
      return

    ctx.setQuery(api.tasks.get, {}, [
      ...current,
      {
        _creationTime: Date.now(),
        _id: 'optimistic_id' as Id<'tasks'>,
        isCompleted: false,
        text,
      },
    ])
  },
})

function handleNewTask() {
  if (newTask.value.trim() === '') {
    return
  }
  addTask({ text: newTask.value })
  newTask.value = ''
}
</script>

<template>
  <div class="task-list-container">
    <div class="header-section">
      <h1>Tasks</h1>
      <form @submit.prevent="handleNewTask">
        <input
          v-model="newTask"
          name="task"
          type="text"
          placeholder="Add a task"
        >
        <button
          type="submit"
        >
          <span v-if="isNewTaskLoading">Saving..</span>
          <span v-else>Save</span>
        </button>
      </form>
      <p v-if="isPending">
        Loading...
      </p>
      <p
        v-if="error"
        class="error"
      >
        Error: {{ error?.message }}
      </p>
    </div>
    <div class="list-section">
      <ul v-if="data">
        <li v-if="data.length === 0">
          No tasks found.
        </li>
        <TaskListItem
          v-for="task in data"
          :key="task._id"
          :task="task"
          :is-pending="isPending"
        />
      </ul>
    </div>
  </div>
</template>

<style scoped>
.task-list-container {
  display: flex;
  flex-direction: column;
  height: 100%;
  min-height: 0;
}

.header-section {
  flex-shrink: 0;
}

h1 {
  font-size: 1.5rem;
  font-weight: 600;
  margin: 0 0 1rem 0;
  color: #1a1a1a;
}

p {
  margin: 0.5rem 0;
  color: #666;
  font-size: 0.9rem;
}

input[type='number'] {
  width: 80px;
  padding: 0.4rem 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 0.9rem;
}

form {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

form input[type='text'] {
  flex: 1;
  padding: 0.6rem 0.75rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 0.95rem;
  transition: border-color 0.2s;
}

form input[type='text']:focus {
  outline: none;
  border-color: #4a90e2;
}

form button {
  padding: 0.6rem 1.25rem;
  background-color: #4a90e2;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 0.95rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
}

form button:hover:not(:disabled) {
  background-color: #357abd;
}

form button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.list-section {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  margin-top: 1rem;
}

ul {
  list-style: none;
  padding: 0;
  margin: 0;
  border: 1px solid #e5e5e5;
  border-radius: 6px;
  overflow: hidden;
}

.error {
  color: #d32f2f;
  background-color: #ffebee;
  padding: 0.75rem 1rem;
  border-radius: 6px;
  margin: 0.5rem 0;
  font-size: 0.9rem;
}
</style>
