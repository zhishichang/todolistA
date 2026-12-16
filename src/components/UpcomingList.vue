<script setup>
import SectionHeader from './SectionHeader.vue'
import ListTag from './ListTag.vue'

defineProps({
  tasks: { type: Array, default: () => [] },
})

const dotColors = {
  Design: '#7c6cf7',
  Work: '#f7a04b',
  Personal: '#3fbf94',
  Marketing: '#5aa9f7',
}
</script>

<template>
  <section class="block">
    <SectionHeader title="Upcoming" :badge="tasks.length" soft>
      <a class="block-link" href="#">View all</a>
    </SectionHeader>

    <ul class="upcoming">
      <li v-for="task in tasks" :key="task.title" class="upcoming-item">
        <span class="list-dot" :style="{ background: dotColors[task.list] }"></span>
        <span class="upcoming-title">{{ task.title }}</span>
        <ListTag :list="task.list" />
        <span class="date-chip">{{ task.date }}</span>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.block {
  margin-bottom: 32px;
}

.block-link {
  font-size: 12.5px;
  font-weight: 600;
  color: var(--accent);
  text-decoration: none;
}

.block-link:hover {
  text-decoration: underline;
}

.upcoming {
  list-style: none;
  margin: 0;
  padding: 0;
  border: 1px solid var(--line);
  border-radius: 18px;
  overflow: hidden;
  background: #fff;
}

.upcoming-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 18px;
  transition: background 0.2s ease;
}

.upcoming-item + .upcoming-item {
  border-top: 1px solid #f4f1fa;
}

.upcoming-item:hover {
  background: #fbfaff;
}

.list-dot {
  width: 9px;
  height: 9px;
  border-radius: 3px;
  flex: none;
}

.upcoming-title {
  flex: 1;
  min-width: 0;
  font-size: 13.5px;
  font-weight: 500;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.date-chip {
  padding: 4px 10px;
  border-radius: 9px;
  background: #f7f5fc;
  color: #8b8798;
  font-size: 11.5px;
  font-weight: 500;
  white-space: nowrap;
}

@media (max-width: 720px) {
  .upcoming-item {
    flex-wrap: wrap;
    gap: 8px 10px;
  }

  .upcoming-title {
    flex: 1 1 100%;
    order: -1;
  }
}
</style>
