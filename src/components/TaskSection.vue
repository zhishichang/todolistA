<script setup>
import { nextTick, reactive, ref, watch } from "vue";
import SectionHeader from "./SectionHeader.vue";
import TaskItem from "./TaskItem.vue";

const props = defineProps({
  title: { type: String, default: "Today" },
  tasks: { type: Array, default: () => [] },
  done: { type: Number, default: 0 },
  adding: { type: Boolean, default: false },
});

const emit = defineEmits(["add", "update:adding"]);

const listOptions = ["Design", "Work", "Personal", "Marketing"];
const priorityOptions = ["Low", "Medium", "High"];

const draft = reactive({ title: "", list: "Personal", priority: "Medium" });
const titleInput = ref(null);

watch(
  () => props.adding,
  (adding) => {
    if (adding) {
      nextTick(() => titleInput.value?.focus());
    } else {
      draft.title = "";
    }
  },
);

function openAdd() {
  emit("update:adding", true);
}

function closeAdd() {
  emit("update:adding", false);
}

function submit() {
  const title = draft.title.trim();
  if (!title) return;

  emit("add", {
    title,
    list: draft.list,
    priority: draft.priority,
    time: new Date().toLocaleTimeString("en-GB", {
      hour: "2-digit",
      minute: "2-digit",
    }),
  });

  draft.title = "";
  nextTick(() => titleInput.value?.focus());
}
</script>

<template>
  <section class="block">
    <SectionHeader :title="title" :badge="`${done} / ${tasks.length}`">
      <span class="block-hint">Sorted by due time</span>
    </SectionHeader>

    <ul class="tasks">
      <TaskItem v-for="task in tasks" :key="task.id" :task="task" />
    </ul>

    <form
      v-if="adding"
      class="add-form"
      @submit.prevent="submit"
      @keydown.esc="closeAdd"
    >
      <input
        ref="titleInput"
        v-model="draft.title"
        class="title-input"
        type="text"
        maxlength="80"
        placeholder="What needs to be done?"
      />

      <select v-model="draft.list" class="select" aria-label="List">
        <option v-for="l in listOptions" :key="l" :value="l">{{ l }}</option>
      </select>

      <select v-model="draft.priority" class="select" aria-label="Priority">
        <option v-for="p in priorityOptions" :key="p" :value="p">
          {{ p }}
        </option>
      </select>

      <button class="confirm-btn" type="submit" :disabled="!draft.title.trim()">
        Add
      </button>

      <button
        class="cancel-btn"
        type="button"
        aria-label="Cancel"
        @click="closeAdd"
      >
        ✕
      </button>
    </form>

    <button v-else class="add-task" type="button" @click="openAdd">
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

.add-form {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto auto auto auto;
  align-items: center;
  gap: 8px;
  padding: 10px 12px;
  border-radius: 16px;
  border: 1.5px solid #d9d0ff;
  background: #fbfaff;
  box-shadow: 0 16px 34px -28px rgba(108, 92, 231, 0.9);
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

.add-form:focus-within {
  border-color: #b3a6f5;
  box-shadow: 0 18px 36px -26px rgba(108, 92, 231, 1);
}

.title-input {
  min-width: 0;
  padding: 6px 2px;
  border: none;
  outline: none;
  background: transparent;
  font-family: inherit;
  font-size: 14px;
  color: var(--ink);
}

.title-input::placeholder {
  color: #b6b1c4;
}

.select {
  appearance: none;
  padding: 6px 24px 6px 10px;
  border: 1px solid var(--line);
  border-radius: 999px;
  background: #fff
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6' viewBox='0 0 10 6' fill='none'%3E%3Cpath d='M1 1l4 4 4-4' stroke='%238b8798' stroke-width='1.6' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E")
    no-repeat right 9px center / 10px 6px;
  font-family: inherit;
  font-size: 11.5px;
  font-weight: 500;
  color: #5f5b6e;
  cursor: pointer;
  outline: none;
}

.select:focus-visible {
  border-color: #b9aef0;
}

.confirm-btn {
  padding: 7px 14px;
  border: none;
  border-radius: 999px;
  background: linear-gradient(135deg, #8b7bff 0%, #6c5ce7 100%);
  color: #fff;
  font-family: inherit;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 8px 18px -10px rgba(108, 92, 231, 0.9);
  transition: opacity 0.2s ease;
}

.confirm-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
  box-shadow: none;
}

.cancel-btn {
  display: grid;
  place-items: center;
  width: 28px;
  height: 28px;
  border: none;
  border-radius: 9px;
  background: transparent;
  color: #a9a4b6;
  font-size: 12px;
  cursor: pointer;
  transition:
    background 0.2s ease,
    color 0.2s ease;
}

.cancel-btn:hover {
  background: #f0edfa;
  color: #6c5ce7;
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

@media (max-width: 720px) {
  .add-form {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  .title-input {
    flex: 1 1 100%;
  }
}
</style>
