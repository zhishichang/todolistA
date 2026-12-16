<script setup>
defineProps({
  nav: { type: Array, default: () => [] },
  lists: { type: Array, default: () => [] },
})
</script>

<template>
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
</template>

<style scoped>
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

@media (max-width: 1024px) {
  .sidebar {
    display: none;
  }
}
</style>
