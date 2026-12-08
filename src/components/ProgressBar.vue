<template>
  <div class="w-full bg-slate-950 rounded-full h-2 overflow-hidden border border-slate-900">
    <div 
      class="h-full rounded-full transition-all duration-300"
      :class="progressColorClass"
      :style="{ width: `${percentage}%` }"
    ></div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  percentage: { type: Number, default: 0 }
});

const progressColorClass = computed(() => {
  if (props.percentage < 35) return 'bg-red-500';
  if (props.percentage < 75) return 'bg-amber-500';
  return 'bg-emerald-500';
});
</script>