<template>
  <div class="bg-slate-800 border border-slate-700/50 rounded-xl overflow-hidden hover:border-slate-600 transition group flex flex-col justify-between">
    <div class="relative aspect-[3/4] bg-slate-950 overflow-hidden">
      <img 
        :src="game.background_image || game.coverArt || 'https://placeholder.com'" 
        :alt="game.name" 
        class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
      />
    </div>
    <div class="p-4 flex-1 flex flex-col justify-between">
      <div class="mb-3">
        <h4 class="font-bold text-sm text-white line-clamp-2 group-hover:text-indigo-400 transition-colors">{{ game.name }}</h4>
        <p class="text-xs text-slate-400 mt-1 font-mono line-clamp-1">
          {{ formattedPlatforms }}
        </p>
      </div>
      
      <slot></slot>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  game: { type: Object, required: true }
});

const formattedPlatforms = computed(() => {
  if (props.game.platform) return props.game.platform;
  if (props.game.platforms) return props.game.platforms.map(p => p.platform.name).join(', ');
  return 'Unknown Platform';
});
</script>