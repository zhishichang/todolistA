<script setup>
defineProps({
  title: { type: String, required: true },
  badge: { type: [String, Number], default: '' },
  soft: { type: Boolean, default: false },
})
</script>

<template>
  <div class="block-head">
    <h2>
      {{ title }}
      <span v-if="badge !== ''" class="badge" :class="{ 'badge--soft': soft }">{{ badge }}</span>
    </h2>
    <slot />
  </div>
</template>

<style scoped>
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
  color: var(--ink);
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
</style>
