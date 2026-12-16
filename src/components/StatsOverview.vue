<script setup>
import { computed } from 'vue'

const props = defineProps({
  stats: { type: Array, default: () => [] },
  done: { type: Number, default: 0 },
  total: { type: Number, default: 0 },
})

const percent = computed(() =>
  props.total ? Math.round((props.done / props.total) * 100) : 0,
)

const ringStyle = computed(() => ({
  background: `conic-gradient(#6c5ce7 0 ${percent.value}%, #e7e1fb ${percent.value}% 100%)`,
}))

const status = computed(() => (percent.value >= 50 ? 'On track' : 'In progress'))
</script>

<template>
  <section class="stats">
    <div v-for="s in stats" :key="s.label" class="stat">
      <span class="stat-label">{{ s.label }}</span>
      <strong class="stat-value">{{ s.value }}</strong>
      <span class="stat-foot" :class="s.tone">{{ s.foot }}</span>
    </div>

    <div class="stat stat--ring">
      <div class="ring" :style="ringStyle">
        <div class="ring-inner"><strong>{{ percent }}%</strong></div>
      </div>
      <div class="ring-text">
        <span class="stat-label">Daily progress</span>
        <strong class="ring-title">{{ status }}</strong>
        <span class="stat-foot">{{ done }} of {{ total }} completed</span>
      </div>
    </div>
  </section>
</template>

<style scoped>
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

@media (max-width: 720px) {
  .stats {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .stat--ring {
    grid-column: span 2;
  }
}
</style>
