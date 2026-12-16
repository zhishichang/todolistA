<script setup>
defineProps({
  eyebrow: { type: String, default: "" },
  greeting: { type: String, default: "" },
  total: { type: Number, default: 0 },
  done: { type: Number, default: 0 },
});

defineEmits(["new-task"]);
</script>

<template>
  <header class="topbar">
    <div class="topbar-text">
      <p class="eyebrow">{{ eyebrow }}</p>
      <h1>{{ greeting }}</h1>
      <p class="subtitle">
        You have <b>{{ total }} tasks</b> planned today — {{ done }} already
        done. Keep the streak alive.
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

      <button class="primary-btn" type="button" @click="$emit('new-task')">
        <span class="plus">+</span>
        New task
      </button>
    </div>
  </header>
</template>

<style scoped>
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
  color: var(--ink);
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
  transition:
    border-color 0.2s ease,
    color 0.2s ease;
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
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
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

@media (max-width: 720px) {
  .topbar {
    flex-direction: column;
  }

  .topbar h1 {
    font-size: 24px;
  }

  .subtitle {
    font-size: 12.5px;
  }
}
</style>
