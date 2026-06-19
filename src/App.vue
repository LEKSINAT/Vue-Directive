<script setup>
import { computed, ref } from 'vue'
import TaskList from './components/TaskList.vue'

const priorityOptions = ['Low', 'Medium', 'High']

const tasks = ref([
  {
    id: 1,
    title: 'Analyze Data',
    description: 'Review the Food Panda app flow and note relationships.',
    priority: 'High',
    isDone: true
  },
  {
    id: 2,
    title: 'Create a Wireframe',
    description: 'Design the website layout before development starts.',
    priority: 'Medium',
    isDone: false
  },
  {
    id: 3,
    title: 'Review Pull Requests',
    description: 'Check team code updates for performance improvements.',
    priority: 'Low',
    isDone: false
  }
])

const newTask = ref({
  title: '',
  description: '',
  priority: 'Medium'
})

const doneCount = computed(() => {
  return tasks.value.filter((task) => task.isDone).length
})

const addTask = () => {
  const title = newTask.value.title.trim()
  const description = newTask.value.description.trim()

  if (!title) {
    return
  }

  tasks.value.push({
    id: Date.now(),
    title,
    description: description || 'No description provided.',
    priority: newTask.value.priority,
    isDone: false
  })

  newTask.value = {
    title: '',
    description: '',
    priority: 'Medium'
  }
}

const handleComplete = (id) => {
  const task = tasks.value.find((item) => item.id === id)

  if (task) {
    task.isDone = true
  }
}

const handleDelete = (id) => {
  tasks.value = tasks.value.filter((task) => task.id !== id)
}
</script>

<template>
  <div class="app-container">
    <h1>Task Manager</h1>
    <p class="summary">{{ doneCount }} of {{ tasks.length }} done</p>

    <form class="task-form" @submit.prevent="addTask">
      <label>
        Task title
        <input
          v-model.trim="newTask.title"
          type="text"
          placeholder="Example: Study Vue directives"
          @keyup.enter="addTask"
        >
      </label>

      <label>
        Description
        <input
          v-model.trim="newTask.description"
          type="text"
          placeholder="Add a short task detail"
          @keyup.enter="addTask"
        >
      </label>

      <label>
        Priority
        <select v-model="newTask.priority">
          <option
            v-for="priority in priorityOptions"
            :key="priority"
            :value="priority"
          >
            {{ priority }}
          </option>
        </select>
      </label>

      <button type="submit">Add Task</button>
    </form>

    <TaskList
      :tasks="tasks"
      @complete="handleComplete"
      @delete="handleDelete"
    />
  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  margin: 0;
  padding: 32px 20px;
  font-family: Arial, sans-serif;
  color: #263238;
  background: linear-gradient(135deg, #eef2ff 0%, #f8fafc 100%);
}

button,
input,
select {
  font: inherit;
}

.app-container {
  max-width: 680px;
  margin: 0 auto;
}

h1 {
  margin: 0;
  text-align: center;
  color: #2c3e50;
}

.summary {
  margin: 8px 0 24px;
  text-align: center;
  font-weight: 700;
  color: #64748b;
}

.task-form {
  display: grid;
  gap: 14px;
  padding: 18px;
  margin-bottom: 22px;
  border: 1px solid #dbe4f0;
  border-radius: 14px;
  background-color: #ffffff;
  box-shadow: 0 12px 30px rgba(15, 23, 42, 0.08);
}

.task-form label {
  display: grid;
  gap: 6px;
  font-weight: 700;
}

.task-form input,
.task-form select {
  width: 100%;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  padding: 10px 12px;
  color: #263238;
  background-color: #ffffff;
}

.task-form input:focus,
.task-form select:focus {
  border-color: #6366f1;
  outline: 3px solid rgba(99, 102, 241, 0.18);
}

.task-form button {
  border: none;
  border-radius: 8px;
  padding: 11px 14px;
  color: #ffffff;
  font-weight: 700;
  cursor: pointer;
  background-color: #4f46e5;
}

.task-form button:hover {
  background-color: #4338ca;
}
</style>
