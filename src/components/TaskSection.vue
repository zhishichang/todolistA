<script setup>
import SectionHeader from './SectionHeader.vue'
import TaskItem from './TaskItem.vue'

defineProps({
  title: { type: String, default: 'Today' },
  tasks: { type: Array, default: () => [] },
  done: { type: Number, default: 0 },
})
</script>

<template>
  <section class="block">
    <SectionHeader :title="title" :badge="`${done} / ${tasks.length}`">
      <span class="block-hint">Sorted by due time</span>
    </SectionHeader>

    <ul class="tasks">
      <TaskItem v-for="task in tasks" :key="task.title" :task="task" />
    </ul>

    <button class="add-task" type="button">
      <span class="plus">+</span>
      Add a new task
    </button>
  </section>
</template>

<style scoped>
.block {
  margin-bottom: 32px;
}

.block-hint {
  font-size: 12px;
  color: #aaa5b8;
}

.tasks {
  list-style: none;
  margin: 0 0 12px;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.add-task {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
  padding: 13px;
  border: 1.5px dashed #e3ddf2;
  border-radius: 16px;
  background: transparent;
  color: #a9a4b6;
  font-family: inherit;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.add-task:hover {
  border-color: #b9aef0;
  background: #fbfaff;
  color: var(--accent);
}

.plus {
  font-size: 16px;
  line-height: 1;
  margin-top: -1px;
}
</style>
