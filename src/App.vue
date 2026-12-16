<script setup>
const nav = [
  { label: 'Today', count: 6, active: true },
  { label: 'Upcoming', count: 9 },
  { label: 'Important', count: 3 },
  { label: 'Completed', count: 24 },
]

const lists = [
  { name: 'Design', count: 8, color: '#7c6cf7' },
  { name: 'Work', count: 5, color: '#f7a04b' },
  { name: 'Personal', count: 3, color: '#3fbf94' },
  { name: 'Marketing', count: 4, color: '#5aa9f7' },
]

const stats = [
  { label: 'Tasks today', value: '6', foot: '+2 since yesterday', tone: 'up' },
  { label: 'Completed', value: '2', foot: '33% of today', tone: 'flat' },
  { label: 'Focus time', value: '3h 20m', foot: '2 deep work sessions', tone: 'flat' },
]

const todayTasks = [
  {
    title: 'Review onboarding flow wireframes',
    list: 'Design',
    tag: 'tag--design',
    time: '09:30',
    priority: 'High',
    priorityClass: 'p-high',
    done: false,
    people: ['MC', 'JD'],
    avatars: ['av1', 'av2'],
  },
  {
    title: 'Weekly sync with product team',
    list: 'Work',
    tag: 'tag--work',
    time: '11:00',
    priority: 'Medium',
    priorityClass: 'p-medium',
    done: false,
    people: ['AM', 'KT', 'RB'],
    avatars: ['av3', 'av4', 'av1'],
  },
  {
    title: 'Update marketing landing page copy',
    list: 'Marketing',
    tag: 'tag--marketing',
    time: '13:30',
    priority: 'Low',
    priorityClass: 'p-low',
    done: false,
    people: ['SL'],
    avatars: ['av2'],
  },
  {
    title: 'Morning run + stretch',
    list: 'Personal',
    tag: 'tag--personal',
    time: '07:00',
    priority: 'Low',
    priorityClass: 'p-low',
    done: true,
    people: ['AM'],
    avatars: ['av4'],
  },
  {
    title: 'Reply to customer feedback thread',
    list: 'Work',
    tag: 'tag--work',
    time: '14:15',
    priority: 'Medium',
    priorityClass: 'p-medium',
    done: true,
    people: ['KT'],
    avatars: ['av3'],
  },
  {
    title: 'Design new empty states for mobile',
    list: 'Design',
    tag: 'tag--design',
    time: '16:00',
    priority: 'High',
    priorityClass: 'p-high',
    done: false,
    people: ['MC', 'AM'],
    avatars: ['av1', 'av4'],
  },
]

const upcomingTasks = [
  { title: 'Prepare Q1 roadmap presentation', list: 'Work', tag: 'tag--work', date: 'Thu, 18 Dec' },
  { title: 'Design system colour audit', list: 'Design', tag: 'tag--design', date: 'Fri, 19 Dec' },
  { title: 'Plan team offsite activities', list: 'Personal', tag: 'tag--personal', date: 'Mon, 22 Dec' },
  { title: 'Draft newsletter for December', list: 'Marketing', tag: 'tag--marketing', date: 'Wed, 24 Dec' },
]
</script>

<template>
  <div class="page">
    <div class="glow glow-a"></div>
    <div class="glow glow-b"></div>

    <div class="shell">
      <!-- Sidebar -->
      <aside class="sidebar">
        <div class="brand">
          <div class="brand-mark">
            <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
              <path
                d="M5 12.5l4.2 4.2L19 7"
                stroke="#fff"
                stroke-width="2.6"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
          </div>
          <span class="brand-name">Todaily</span>
        </div>

        <nav class="nav">
          <a
            v-for="item in nav"
            :key="item.label"
            class="nav-item"
            :class="{ active: item.active }"
            href="#"
          >
            <span class="nav-label">{{ item.label }}</span>
            <span class="nav-count">{{ item.count }}</span>
          </a>
        </nav>

        <div class="divider"></div>

        <p class="section-label">My lists</p>
        <ul class="lists">
          <li v-for="l in lists" :key="l.name" class="list-item">
            <span class="list-dot" :style="{ background: l.color }"></span>
            <span class="list-name">{{ l.name }}</span>
            <span class="list-count">{{ l.count }}</span>
          </li>
        </ul>

        <div class="goal-card">
          <div class="goal-head">
            <span>Weekly goal</span>
            <strong>68%</strong>
          </div>
          <p>18 of 26 tasks completed</p>
          <div class="goal-bar"><span></span></div>
        </div>

        <div class="profile">
          <div class="profile-avatar">AM</div>
          <div class="profile-text">
            <strong>Alex Morgan</strong>
            <span>Product designer</span>
          </div>
          <span class="profile-dot"></span>
        </div>
      </aside>

      <!-- Main -->
      <main class="main">
        <header class="topbar">
          <div class="topbar-text">
            <p class="eyebrow">Tuesday, 16 December</p>
            <h1>Good morning, Alex</h1>
            <p class="subtitle">
              You have <b>6 tasks</b> planned today — 2 already done. Keep the streak alive.
            </p>
          </div>
          <div class="top-actions">
            <button class="icon-btn" type="button" aria-label="Notifications">
              <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path
                  d="M18 8a6 6 0 10-12 0c0 5-2 6-2 6h16s-2-1-2-6Z"
                  stroke="currentColor"
                  stroke-width="1.7"
                  stroke-linejoin="round"
                />
                <path
                  d="M10.3 20a2 2 0 003.4 0"
                  stroke="currentColor"
                  stroke-width="1.7"
                  stroke-linecap="round"
                />
              </svg>
              <span class="icon-dot"></span>
            </button>
            <button class="primary-btn" type="button">
              <span class="plus">+</span>
              New task
            </button>
          </div>
        </header>

        <section class="stats">
          <div v-for="s in stats" :key="s.label" class="stat">
            <span class="stat-label">{{ s.label }}</span>
            <strong class="stat-value">{{ s.value }}</strong>
            <span class="stat-foot" :class="s.tone">{{ s.foot }}</span>
          </div>

          <div class="stat stat--ring">
            <div class="ring">
              <div class="ring-inner"><strong>33%</strong></div>
            </div>
            <div class="ring-text">
              <span class="stat-label">Daily progress</span>
              <strong class="ring-title">On track</strong>
              <span class="stat-foot">2 of 6 completed</span>
            </div>
          </div>
        </section>

        <section class="block">
          <div class="block-head">
            <h2>
              Today
              <span class="badge">2 / 6</span>
            </h2>
            <span class="block-hint">Sorted by due time</span>
          </div>

          <ul class="tasks">
            <li
              v-for="task in todayTasks"
              :key="task.title"
              class="task"
              :class="{ done: task.done }"
            >
              <span class="check" :class="{ checked: task.done }"></span>

              <div class="task-body">
                <p class="task-title">{{ task.title }}</p>
                <div class="meta">
                  <span class="tag" :class="task.tag">{{ task.list }}</span>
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

              <span class="priority" :class="task.priorityClass">{{ task.priority }}</span>

              <div class="avatars">
                <span
                  v-for="(person, i) in task.people"
                  :key="person + i"
                  class="avatar"
                  :class="task.avatars[i]"
                  >{{ person }}</span
                >
              </div>
            </li>
          </ul>

          <button class="add-task" type="button">
            <span class="plus">+</span>
            Add a new task
          </button>
        </section>

        <section class="block">
          <div class="block-head">
            <h2>
              Upcoming
              <span class="badge badge--soft">4</span>
            </h2>
            <a class="block-link" href="#">View all</a>
          </div>

          <ul class="upcoming">
            <li v-for="task in upcomingTasks" :key="task.title" class="upcoming-item">
              <span class="list-dot" :class="task.tag.replace('tag--', 'dot--')"></span>
              <span class="upcoming-title">{{ task.title }}</span>
              <span class="tag" :class="task.tag">{{ task.list }}</span>
              <span class="date-chip">{{ task.date }}</span>
            </li>
          </ul>
        </section>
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
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC',
    'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
  color: var(--ink);
  background:
    radial-gradient(1000px 520px at 8% -10%, #efe9ff 0%, rgba(239, 233, 255, 0) 60%),
    radial-gradient(900px 500px at 100% 0%, #ffe9e1 0%, rgba(255, 233, 225, 0) 55%),
    radial-gradient(900px 620px at 50% 120%, #e3f6ef 0%, rgba(227, 246, 239, 0) 60%),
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

/* ---------- Sidebar ---------- */
.sidebar {
  display: flex;
  flex-direction: column;
  gap: 22px;
  padding: 28px 20px 22px;
  background: linear-gradient(180deg, #fbfaff 0%, #f7f5fd 100%);
  border-right: 1px solid var(--line);
  box-sizing: border-box;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 6px;
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 34px;
  height: 34px;
  border-radius: 11px;
  background: linear-gradient(135deg, #8b7bff 0%, #6c5ce7 100%);
  box-shadow: 0 8px 16px -6px rgba(108, 92, 231, 0.7);
}

.brand-mark svg {
  width: 18px;
  height: 18px;
}

.brand-name {
  font-size: 17px;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.nav {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 12px;
  color: #5f5b6e;
  font-size: 14px;
  text-decoration: none;
  transition: background 0.2s ease, color 0.2s ease;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.75);
  color: var(--ink);
}

.nav-item.active {
  background: #ffffff;
  color: var(--ink);
  font-weight: 600;
  box-shadow: 0 6px 18px -10px rgba(60, 48, 110, 0.35);
}

.nav-item.active .nav-label::before {
  content: '';
  display: inline-block;
  width: 6px;
  height: 6px;
  margin-right: 8px;
  border-radius: 50%;
  background: var(--accent);
  vertical-align: middle;
}

.nav-count {
  margin-left: auto;
  min-width: 22px;
  padding: 2px 7px;
  border-radius: 999px;
  background: #f0edfa;
  color: var(--muted);
  font-size: 11px;
  font-weight: 600;
  text-align: center;
}

.nav-item.active .nav-count {
  background: var(--accent-soft);
  color: var(--accent);
}

.divider {
  height: 1px;
  margin: 0 6px;
  background: var(--line);
}

.section-label {
  margin: 0 0 2px;
  padding: 0 12px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #a7a2b5;
}

.lists {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.list-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 12px;
  border-radius: 10px;
  font-size: 13.5px;
  color: #5f5b6e;
  transition: background 0.2s ease;
}

.list-item:hover {
  background: rgba(255, 255, 255, 0.75);
}

.list-dot {
  width: 9px;
  height: 9px;
  border-radius: 3px;
  flex: none;
}

.list-name {
  flex: 1;
}

.list-count {
  font-size: 11.5px;
  color: #b0abbd;
}

.goal-card {
  margin-top: auto;
  padding: 16px;
  border-radius: 18px;
  background: linear-gradient(160deg, #ffffff 0%, #f4f1ff 100%);
  border: 1px solid #ece7fd;
  box-shadow: 0 12px 30px -22px rgba(60, 48, 110, 0.5);
}

.goal-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  font-size: 13px;
  font-weight: 600;
}

.goal-head strong {
  font-size: 15px;
  color: var(--accent);
}

.goal-card p {
  margin: 6px 0 12px;
  font-size: 12px;
  color: var(--muted);
}

.goal-bar {
  height: 6px;
  border-radius: 999px;
  background: #e9e4fb;
  overflow: hidden;
}

.goal-bar span {
  display: block;
  width: 68%;
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg, #8b7bff, #6c5ce7);
}

.profile {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 6px 0;
  border-top: 1px solid var(--line);
}

.profile-avatar {
  display: grid;
  place-items: center;
  width: 38px;
  height: 38px;
  border-radius: 50%;
  background: linear-gradient(135deg, #ffb199, #ff7a6b);
  color: #fff;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.02em;
  box-shadow: 0 0 0 3px #fff;
}

.profile-text {
  display: flex;
  flex-direction: column;
  gap: 2px;
  line-height: 1.3;
}

.profile-text strong {
  font-size: 13px;
  font-weight: 600;
}

.profile-text span {
  font-size: 11.5px;
  color: var(--muted);
}

.profile-dot {
  width: 8px;
  height: 8px;
  margin-left: auto;
  border-radius: 50%;
  background: #3fbf94;
  box-shadow: 0 0 0 3px rgba(63, 191, 148, 0.18);
}

/* ---------- Main ---------- */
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

.topbar {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 24px;
  margin-bottom: 26px;
}

.eyebrow {
  margin: 0 0 8px;
  font-size: 11.5px;
  font-weight: 600;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--accent);
}

.topbar h1 {
  margin: 0;
  font-size: 30px;
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1.2;
}

.subtitle {
  margin: 10px 0 0;
  max-width: 460px;
  font-size: 13.5px;
  line-height: 1.6;
  color: var(--muted);
}

.subtitle b {
  color: var(--ink);
  font-weight: 600;
}

.top-actions {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: none;
  padding-top: 4px;
}

.icon-btn {
  position: relative;
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  border-radius: 14px;
  border: 1px solid var(--line);
  background: #fff;
  color: #6a6579;
  cursor: pointer;
  transition: border-color 0.2s ease, color 0.2s ease;
}

.icon-btn:hover {
  border-color: #d8d0f6;
  color: var(--accent);
}

.icon-btn svg {
  width: 19px;
  height: 19px;
}

.icon-dot {
  position: absolute;
  top: 10px;
  right: 11px;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #ff6b6b;
  box-shadow: 0 0 0 2px #fff;
}

.primary-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 11px 18px;
  border: none;
  border-radius: 14px;
  background: linear-gradient(135deg, #8b7bff 0%, #6c5ce7 100%);
  color: #fff;
  font-family: inherit;
  font-size: 13.5px;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 14px 26px -14px rgba(108, 92, 231, 0.85);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.primary-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 18px 30px -14px rgba(108, 92, 231, 0.9);
}

.plus {
  font-size: 16px;
  line-height: 1;
  margin-top: -1px;
}

/* ---------- Stats ---------- */
.stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr)) minmax(0, 1.5fr);
  gap: 14px;
  margin-bottom: 30px;
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 16px 18px;
  border-radius: 18px;
  border: 1px solid var(--line);
  background: linear-gradient(180deg, #ffffff 0%, #fdfcff 100%);
  box-shadow: 0 14px 34px -30px rgba(45, 35, 90, 0.6);
}

.stat-label {
  font-size: 11.5px;
  font-weight: 600;
  letter-spacing: 0.04em;
  color: #a09bad;
}

.stat-value {
  font-size: 25px;
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1.15;
}

.stat-foot {
  font-size: 11.5px;
  color: var(--muted);
}

.stat-foot.up {
  color: #2fae83;
}

.stat--ring {
  flex-direction: row;
  align-items: center;
  gap: 16px;
  background: linear-gradient(135deg, #f6f2ff 0%, #fdfbff 100%);
  border-color: #ece7fd;
}

.ring {
  display: grid;
  place-items: center;
  width: 66px;
  height: 66px;
  flex: none;
  border-radius: 50%;
  background: conic-gradient(#6c5ce7 0 33%, #e7e1fb 33% 100%);
}

.ring-inner {
  display: grid;
  place-items: center;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: #fff;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.ring-text {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 0;
}

.ring-title {
  font-size: 15px;
  font-weight: 650;
  color: var(--accent);
}

/* ---------- Task block ---------- */
.block {
  margin-bottom: 32px;
}

.block-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 14px;
}

.block-head h2 {
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 0;
  font-size: 17px;
  font-weight: 650;
  letter-spacing: -0.015em;
}

.badge {
  padding: 3px 9px;
  border-radius: 999px;
  background: var(--accent-soft);
  color: var(--accent);
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.01em;
}

.badge--soft {
  background: #f3f2f7;
  color: #9a95a8;
}

.block-hint {
  font-size: 12px;
  color: #aaa5b8;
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

.tasks {
  list-style: none;
  margin: 0 0 12px;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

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

.tag {
  padding: 2px 8px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.01em;
  white-space: nowrap;
}

.tag--design {
  background: #f0edff;
  color: #6f5ce0;
}

.tag--work {
  background: #fff3e4;
  color: #cf8a2c;
}

.tag--personal {
  background: #e7f8f1;
  color: #2f9f7b;
}

.tag--marketing {
  background: #e9f3ff;
  color: #3d86d8;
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

/* ---------- Upcoming ---------- */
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

.dot--design {
  background: #7c6cf7;
}

.dot--work {
  background: #f7a04b;
}

.dot--personal {
  background: #3fbf94;
}

.dot--marketing {
  background: #5aa9f7;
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

/* ---------- Responsive ---------- */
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

  .sidebar {
    display: none;
  }

  .main {
    padding: 26px 22px 32px;
    overflow: visible;
  }
}

@media (max-width: 720px) {
  .stats {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .stat--ring {
    grid-column: span 2;
  }

  .topbar {
    flex-direction: column;
  }

  .topbar h1 {
    font-size: 24px;
  }

  .subtitle {
    font-size: 12.5px;
  }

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
