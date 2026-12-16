<script setup>
import { computed, ref } from "vue";
import AppSidebar from "./components/AppSidebar.vue";
import AppTopbar from "./components/AppTopbar.vue";
import StatsOverview from "./components/StatsOverview.vue";
import TaskSection from "./components/TaskSection.vue";
import UpcomingList from "./components/UpcomingList.vue";

const navItems = [
  { label: "Today", count: 6, active: true },
  { label: "Upcoming", count: 9 },
  { label: "Important", count: 3 },
  { label: "Completed", count: 24 },
];

const lists = [
  { name: "Design", count: 8, color: "#7c6cf7" },
  { name: "Work", count: 5, color: "#f7a04b" },
  { name: "Personal", count: 3, color: "#3fbf94" },
  { name: "Marketing", count: 4, color: "#5aa9f7" },
];

const todayTasks = [
  {
    title: "Review onboarding flow wireframes",
    list: "Design",
    time: "09:30",
    priority: "High",
    done: false,
    people: ["MC", "JD"],
  },
  {
    title: "Weekly sync with product team",
    list: "Work",
    time: "11:00",
    priority: "Medium",
    done: false,
    people: ["AM", "KT", "RB"],
  },
  {
    title: "Update marketing landing page copy",
    list: "Marketing",
    time: "13:30",
    priority: "Low",
    done: false,
    people: ["SL"],
  },
  {
    title: "Morning run + stretch",
    list: "Personal",
    time: "07:00",
    priority: "Low",
    done: true,
    people: ["AM"],
  },
  {
    title: "Reply to customer feedback thread",
    list: "Work",
    time: "14:15",
    priority: "Medium",
    done: true,
    people: ["KT"],
  },
  {
    title: "Design new empty states for mobile",
    list: "Design",
    time: "16:00",
    priority: "High",
    done: false,
    people: ["MC", "AM"],
  },
];

const upcomingTasks = [
  {
    title: "Prepare Q1 roadmap presentation",
    list: "Work",
    date: "Thu, 18 Dec",
  },
  { title: "Design system colour audit", list: "Design", date: "Fri, 19 Dec" },
  {
    title: "Plan team offsite activities",
    list: "Personal",
    date: "Mon, 22 Dec",
  },
  {
    title: "Draft newsletter for December",
    list: "Marketing",
    date: "Wed, 24 Dec",
  },
];

let taskId = 0;
const tasks = ref(todayTasks.map((task) => ({ id: ++taskId, ...task })));
const isAdding = ref(false);

const doneToday = computed(
  () => tasks.value.filter((task) => task.done).length,
);

const progress = computed(() =>
  tasks.value.length
    ? Math.round((doneToday.value / tasks.value.length) * 100)
    : 0,
);

const stats = computed(() => [
  {
    label: "Tasks today",
    value: String(tasks.value.length),
    foot: "+2 since yesterday",
    tone: "up",
  },
  {
    label: "Completed",
    value: String(doneToday.value),
    foot: `${progress.value}% of today`,
    tone: "flat",
  },
  {
    label: "Focus time",
    value: "3h 20m",
    foot: "2 deep work sessions",
    tone: "flat",
  },
]);

function addTask(task) {
  tasks.value.push({ id: ++taskId, done: false, people: ["AM"], ...task });
}
</script>

<template>
  <div class="page">
    <div class="glow glow-a"></div>
    <div class="glow glow-b"></div>

    <div class="shell">
      <AppSidebar :nav="navItems" :lists="lists" />

      <main class="main">
        <AppTopbar
          eyebrow="Tuesday, 16 December"
          greeting="Good morning, Alex"
          :total="tasks.length"
          :done="doneToday"
          @new-task="isAdding = true"
        />

        <StatsOverview :stats="stats" :done="doneToday" :total="tasks.length" />

        <TaskSection
          title="Today"
          :tasks="tasks"
          :done="doneToday"
          :adding="isAdding"
          @add="addTask"
          @update:adding="isAdding = $event"
        />

        <UpcomingList :tasks="upcomingTasks" />
      </main>
    </div>
  </div>
</template>

<style>
html,
body,
#app {
  min-height: 100%;
}

body {
  margin: 0;
}

#app {
  width: 100%;
  max-width: none;
  margin: 0;
  border: none;
  text-align: left;
  display: block;
}
</style>

<style scoped>
.page {
  --ink: #1d1b26;
  --muted: #8b8798;
  --line: #eeeaf5;
  --accent: #6c5ce7;
  --accent-soft: #efecff;
  --card: #ffffff;

  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 24px;
  box-sizing: border-box;
  font-family:
    "Inter",
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    "PingFang SC",
    "Hiragino Sans GB",
    "Microsoft YaHei",
    sans-serif;
  color: var(--ink);
  background:
    radial-gradient(
      1000px 520px at 8% -10%,
      #efe9ff 0%,
      rgba(239, 233, 255, 0) 60%
    ),
    radial-gradient(
      900px 500px at 100% 0%,
      #ffe9e1 0%,
      rgba(255, 233, 225, 0) 55%
    ),
    radial-gradient(
      900px 620px at 50% 120%,
      #e3f6ef 0%,
      rgba(227, 246, 239, 0) 60%
    ),
    #f6f4ef;
  overflow: hidden;
}

.glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  opacity: 0.55;
  pointer-events: none;
}

.glow-a {
  width: 340px;
  height: 340px;
  top: -120px;
  left: 12%;
  background: #cbbcff;
}

.glow-b {
  width: 380px;
  height: 380px;
  right: -80px;
  bottom: -140px;
  background: #ffd3c2;
}

.shell {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: 264px minmax(0, 1fr);
  width: 100%;
  max-width: 1180px;
  height: min(880px, calc(100vh - 80px));
  min-height: 620px;
  background: var(--card);
  border-radius: 28px;
  box-shadow:
    0 40px 80px -32px rgba(45, 35, 90, 0.32),
    0 2px 0 rgba(255, 255, 255, 0.8) inset;
  overflow: hidden;
}

.main {
  padding: 36px 40px 40px;
  overflow-y: auto;
  box-sizing: border-box;
  scrollbar-width: thin;
  scrollbar-color: #ddd6f0 transparent;
}

.main::-webkit-scrollbar {
  width: 6px;
}

.main::-webkit-scrollbar-thumb {
  background: #ddd6f0;
  border-radius: 999px;
}

@media (max-width: 1024px) {
  .page {
    padding: 24px 16px;
  }

  .shell {
    grid-template-columns: minmax(0, 1fr);
    height: auto;
    min-height: calc(100vh - 48px);
    border-radius: 24px;
  }

  .main {
    padding: 26px 22px 32px;
    overflow: visible;
  }
}
</style>
