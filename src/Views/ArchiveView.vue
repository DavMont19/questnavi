<template>
  <div>
    <h2 class="text-2xl font-bold mb-8 flex items-center gap-2">
      <span>📜</span> The Historical Archive
    </h2>

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      
      <!-- Finished Games Column -->
      <div class="bg-slate-800/40 border border-slate-800 rounded-xl p-6">
        <h3 class="text-lg font-bold text-emerald-400 mb-4 flex items-center gap-2">
          <span>🏆</span> Finished Games (100%)
        </h3>
        <div v-if="finishedGames.length === 0" class="text-sm text-slate-500 py-6 text-center">
          No completed games yet. Hit 100% on a quest to archive it here!
        </div>
        <div v-else class="space-y-3">
          <div v-for="game in finishedGames" :key="game.id" class="flex gap-4 p-3 bg-slate-800 border border-slate-700/50 rounded-lg items-center justify-between">
            <div class="flex gap-4 items-center">
              <img :src="game.coverArt || 'https://placeholder.com'" class="w-12 h-16 object-cover rounded bg-slate-900" />
              <div>
                <h4 class="font-bold text-sm text-white">{{ game.name }}</h4>
                <p class="text-xs text-slate-400 font-mono">{{ game.platform }}</p>
              </div>
            </div>
            <button @click="reviveQuest(game)" class="text-xs text-indigo-400 hover:underline cursor-pointer">
              ↩️ Re-open
            </button>
          </div>
        </div>
      </div>

      <!-- Retired Games Column -->
      <div class="bg-slate-800/40 border border-slate-800 rounded-xl p-6">
        <h3 class="text-lg font-bold text-red-400 mb-4 flex items-center gap-2">
          <span>🏳️</span> Retired Games (Shelved)
        </h3>
        <div v-if="retiredGames.length === 0" class="text-sm text-slate-500 py-6 text-center">
          No shelved or abandoned games yet.
        </div>
        <div v-else class="space-y-3">
          <div v-for="game in retiredGames" :key="game.id" class="flex gap-4 p-3 bg-slate-800 border border-slate-700/50 rounded-lg items-center justify-between">
            <div class="flex gap-4 items-center">
              <img :src="game.coverArt || 'https://placeholder.com'" class="w-12 h-16 object-cover rounded bg-slate-900" />
              <div>
                <h4 class="font-bold text-sm text-white line-clamp-1">{{ game.name }}</h4>
                <p class="text-xs text-slate-400 font-mono">Shelved at {{ game.progress }}%</p>
              </div>
            </div>
            <button @click="reviveQuest(game)" class="text-xs bg-slate-700 hover:bg-slate-600 px-3 py-1.5 rounded text-slate-200 cursor-pointer">
              Resume
            </button>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({ games: Array });
const emit = defineEmits(['update-game']);

const finishedGames = computed(() => props.games.filter(g => g.status === 'Finished'));
const retiredGames = computed(() => props.games.filter(g => g.status === 'Retired'));

const reviveQuest = (game) => {
  game.status = 'In Progress';
  if (game.progress === 100) game.progress = 95;
  emit('update-game', game);
};
</script>