<script setup>
import BaseCard from './BaseCard.vue'

defineProps({
  task: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['complete', 'delete'])
</script>

<template>
  <BaseCard>
    <template #header>
      <div class="card-title-row">
        <h3 :class="{ completed: task.isDone }">{{ task.title }}</h3>
        <span
          class="priority-badge"
          :class="{
            'priority-low': task.priority === 'Low',
            'priority-medium': task.priority === 'Medium',
            'priority-high': task.priority === 'High'
          }"
        >
          {{ task.priority }}
        </span>
      </div>
    </template>

    <p>{{ task.description }}</p>

    <div class="actions-row">
      <span class="status-badge" :class="task.isDone ? 'done' : 'pending'">
        {{ task.isDone ? 'Completed' : 'Pending' }}
      </span>

      <div class="buttons">
        <button
          v-if="!task.isDone"
          class="btn-complete"
          @click="emit('complete', task.id)"
        >
          Complete
        </button>
        <button class="btn-delete" @click="emit('delete', task.id)">
          Delete
        </button>
      </div>
    </div>
  </BaseCard>
</template>

<style scoped>
.card-title-row,
.actions-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}

.actions-row {
  margin-top: 15px;
}

.buttons {
  display: flex;
  gap: 8px;
}

button {
  border: none;
  padding: 6px 11px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 700;
}

.btn-complete {
  color: #ffffff;
  background-color: #3b82f6;
}

.btn-delete {
  color: #ffffff;
  background-color: #ef4444;
}

h3 {
  margin: 0;
  color: #2c3e50;
}

p {
  margin: 0;
  color: #475569;
}

.completed {
  text-decoration: line-through;
  color: #94a3b8;
}

.status-badge,
.priority-badge {
  display: inline-block;
  font-size: 0.8rem;
  padding: 5px 9px;
  border-radius: 999px;
  font-weight: 700;
  white-space: nowrap;
}

.pending {
  color: #92400e;
  background-color: #fef3c7;
}

.done {
  color: #065f46;
  background-color: #d1fae5;
}

.priority-low {
  color: #166534;
  background-color: #dcfce7;
}

.priority-medium {
  color: #854d0e;
  background-color: #fef9c3;
}

.priority-high {
  color: #991b1b;
  background-color: #fee2e2;
}
</style>
