<template>
  <span 
    class="text-[10px] font-bold px-2 py-0.5 rounded-full uppercase tracking-wider font-mono border"
    :class="badgeColors"
  >
    {{ status }}
  </span>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  status: { type: String, default: 'In Progress' }
});

const badgeColors = computed(() => {
  switch (props.status) {
    case 'Finished':
      return 'bg-emerald-500/10 text-emerald-400 border-emerald-500/20';
    case 'Retired':
      return 'bg-red-500/10 text-red-400 border-red-500/20';
    default:
      return 'bg-amber-500/10 text-amber-400 border-amber-500/20';
  }
});
</script>