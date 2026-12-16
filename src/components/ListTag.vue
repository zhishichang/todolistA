<script setup>
import ListTag from "./ListTag.vue";

defineProps({
  list: { type: String, required: true },
});
</script>

<template>
  <span class="tag" :class="'tag--' + list.toLowerCase()">!!!!{{ list }}</span>
</template>

<style scoped>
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
</style>
