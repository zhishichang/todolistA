<script setup>
import { computed } from 'vue'
import ListTag from './ListTag.vue'

const props = defineProps({
  task: { type: Object, required: true },
})

const priorityClass = computed(() => 'p-' + props.task.priority.toLowerCase())

const avatarPool = ['av1', 'av2', 'av3', 'av4']
const avatarClass = (index) => avatarPool[index % avatarPool.length]
</script>

<template>
  <li class="task" :class="{ done: task.done }">
    <span class="check" :class="{ checked: task.done }"></span>

    <div class="task-body">
      <p class="task-title">{{ task.title }}</p>
      <div class="meta">
        <ListTag :list="task.list" />
        <span class="meta-time">
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <circle cx="12" cy="12" r="8.5" stroke="currentColor" stroke-width="1.7" />
            <path
              d="M12 8v4.4l2.8 1.6"
              stroke="currentColor"
              stroke-width="1.7"
              stroke-linecap="round"
            />
          </svg>
          {{ task.time }}
        </span>
      </div>
    </div>

    <span class="priority" :class="priorityClass">{{ task.priority }}</span>

    <div class="avatars">
      <span
        v-for="(person, i) in task.people"
        :key="person + i"
        class="avatar"
        :class="avatarClass(i)"
        >{{ person }}</span
      >
    </div>
  </li>
</template>

<style scoped>
.task {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr) auto auto;
  align-items: center;
  gap: 14px;
  padding: 13px 14px;
  border-radius: 16px;
  border: 1px solid transparent;
  transition: background 0.2s ease, border-color 0.2s ease;
}

.task:hover {
  background: #fbfaff;
  border-color: #f1edfb;
}

.check {
  position: relative;
  width: 20px;
  height: 20px;
  border-radius: 7px;
  border: 1.8px solid #d9d3ea;
  background: #fff;
  flex: none;
  transition: border-color 0.2s ease;
}

.task:hover .check {
  border-color: #b9aef0;
}

.check.checked {
  border-color: transparent;
  background: linear-gradient(135deg, #8b7bff, #6c5ce7);
}

.check.checked::after {
  content: '';
  position: absolute;
  left: 6.5px;
  top: 2.5px;
  width: 5px;
  height: 10px;
  border: solid #fff;
  border-width: 0 2px 2px 0;
  transform: rotate(42deg);
}

.task-body {
  min-width: 0;
}

.task-title {
  margin: 0;
  font-size: 14px;
  font-weight: 550;
  line-height: 1.45;
  letter-spacing: -0.005em;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.task.done .task-title {
  color: #a9a4b6;
  text-decoration: line-through;
  text-decoration-thickness: 1.5px;
  text-decoration-color: #cdc8dc;
}

.meta {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 5px;
}

.meta-time {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 11.5px;
  color: #a9a4b6;
}

.meta-time svg {
  width: 12px;
  height: 12px;
}

.priority {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 9px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 600;
  white-space: nowrap;
}

.priority::before {
  content: '';
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: currentColor;
}

.p-high {
  background: #ffeceb;
  color: #e05b52;
}

.p-medium {
  background: #fff6e5;
  color: #cf8a2c;
}

.p-low {
  background: #eef7f1;
  color: #4b9b76;
}

.avatars {
  display: flex;
  justify-content: flex-end;
  padding-left: 6px;
}

.avatar {
  display: grid;
  place-items: center;
  width: 26px;
  height: 26px;
  margin-left: -7px;
  border-radius: 50%;
  border: 2px solid #fff;
  color: #fff;
  font-size: 9.5px;
  font-weight: 700;
  letter-spacing: 0.02em;
}

.avatar:first-child {
  margin-left: 0;
}

.av1 {
  background: linear-gradient(135deg, #9b8bff, #6c5ce7);
}

.av2 {
  background: linear-gradient(135deg, #ffb199, #ff7a6b);
}

.av3 {
  background: linear-gradient(135deg, #6fd3b4, #2fae8b);
}

.av4 {
  background: linear-gradient(135deg, #7fb8ff, #4a86e8);
}

@media (max-width: 720px) {
  .task {
    grid-template-columns: auto minmax(0, 1fr) auto;
    row-gap: 8px;
  }

  .avatars {
    display: none;
  }

  .task-title {
    white-space: normal;
  }
}
</style>
