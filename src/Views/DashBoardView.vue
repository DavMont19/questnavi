<template>
  <div>
    <div class="flex justify-between items-center mb-8">
      <h2 class="text-2xl font-bold tracking-tight text-slate-100 flex items-center gap-2">
        <span>⚔️</span> Active Quests
      </h2>
      <router-link to="/search" class="bg-indigo-600 hover:bg-indigo-500 text-white px-4 py-2 rounded text-sm font-medium transition shadow-lg shadow-indigo-600/20">
        + Track New Game
      </router-link>
    </div>

    <!-- Empty State -->
    <div v-if="activeQuests.length === 0" class="text-center py-16 bg-slate-800/50 rounded-xl border border-dashed border-slate-700">
      <p class="text-slate-400">No active quests found. Click "+ Track New Game" to start your backlog!</p>
    </div>

    <!-- Active Games Grid -->
    <div v-else class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <div v-for="game in activeQuests" :key="game.id" class="bg-slate-800 border border-slate-700/60 rounded-xl p-5 shadow-xl flex flex-col sm:flex-row gap-5">
        <img :src="game.coverArt || 'https://placeholder.com'" :alt="game.name" class="w-full sm:w-32 h-44 object-cover rounded-lg shadow-md bg-slate-950" />
        
        <div class="flex-1 flex flex-col justify-between">
          <div>
            <div class="flex justify-between items-start gap-2">
              <h3 class="text-lg font-bold text-white line-clamp-1">{{ game.name }}</h3>
              <StatusBadge :status="game.status" />
            </div>
            <div class="flex justify-between items-center mt-1">
              <p class="text-xs text-slate-400 font-mono">{{ game.platform }}</p>
              <button @click="retireGame(game)" class="text-[11px] text-slate-400 hover:text-red-400 underline cursor-pointer">
                Retire Game
              </button>
            </div>
            
            <!-- Last Session Notes -->
            <div class="mt-3">
              <label class="text-xs font-semibold text-slate-400 uppercase tracking-wider block mb-1">Last Session Notes</label>
              <textarea 
                v-model="game.lastNotes"
                placeholder="Where did you leave off? (e.g., Need key for Tartarus floor 42...)"
                class="w-full bg-slate-900 border border-slate-700/80 rounded-md p-2 text-xs text-slate-200 focus:outline-none focus:border-indigo-500 resize-none h-16"
              ></textarea>
            </div>
          </div>

          <!-- Progress Slider -->
          <div class="mt-4 sm:mt-0">
            <div class="flex justify-between text-xs font-semibold mb-1">
              <span class="text-slate-400">Completion</span>
              <span class="text-indigo-400 font-mono">{{ game.progress }}%</span>
            </div>
            <ProgressBar :percentage="game.progress" class="mb-3" />
            <input 
              type="range" min="0" max="100" 
              v-model.number="game.progress" 
              @change="evaluateProgression(game)"
              class="w-full accent-indigo-500 h-1 bg-slate-900 rounded-lg cursor-pointer"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';
import ProgressBar from '../components/ProgressBar.vue';
import StatusBadge from '../components/StatusBadge.vue';

const props = defineProps({ games: Array });
const emit = defineEmits(['update-game']);

const activeQuests = computed(() => {
  return props.games.filter(game => game.status === 'In Progress');
});

const evaluateProgression = (game) => {
  if (game.progress === 100) {
    game.status = 'Finished';
  }
  emit('update-game', game);
};

const retireGame = (game) => {
  game.status = 'Retired';
  emit('update-game', game);
};
</script>