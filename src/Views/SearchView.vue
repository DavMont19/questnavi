<template>
  <div>
    <h2 class="text-2xl font-bold mb-6 flex items-center gap-2">
      <span>🔍</span> Discover Video Games
    </h2>

    <SearchBar @search="executeApiSearch" :loading="isFetching" />

    <p v-if="apiError" class="text-red-400 text-sm mt-4">⚠️ {{ apiError }}</p>

    <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-6 mt-8">
      <GameCard v-for="result in searchResults" :key="result.id" :game="result">
        <button 
          @click="addGameToTracker(result)"
          :disabled="isAlreadyTracked(result.id)"
          class="w-full text-center py-2 px-3 text-xs font-semibold rounded transition-colors cursor-pointer"
          :class="isAlreadyTracked(result.id) ? 'bg-slate-700 text-slate-500 cursor-not-allowed' : 'bg-indigo-600 hover:bg-indigo-500 text-white'"
        >
          {{ isAlreadyTracked(result.id) ? 'Already Tracked' : '+ Add Quest Log' }}
        </button>
      </GameCard>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import SearchBar from '../components/SearchBar.vue';
import GameCard from '../components/GameCard.vue';

const props = defineProps({ games: Array });
const emit = defineEmits(['update-game']);
const router = useRouter();

const searchResults = ref([]);
const isFetching = ref(false);
const apiError = ref('');

// PASTE API KEY FROM https://rawg.io HERE:
const RAWG_API_KEY = '31207c8ce7384bb181e754474af47ce1'; 

const executeApiSearch = async (searchQuery) => {
  if (!searchQuery.trim()) return;
  isFetching.value = true;
  apiError.value = '';
  
  try {
    const protocol = 'https://';
    const host = 'api.rawg.io';
    const endpoint = '/api/games';
    const url = `${protocol}${host}${endpoint}?key=${RAWG_API_KEY}&search=${encodeURIComponent(searchQuery)}&page_size=10`;
    
    const response = await fetch(url);
    
    if (!response.ok) throw new Error('HTTP Error: ' + response.status);
    const data = await response.json();
    searchResults.value = data.results;
  } catch (err) {
    console.error('RAWG Fetch Error:', err);
    apiError.value = err.message;
  } finally {
    isFetching.value = false;
  }
};
const isAlreadyTracked = (apiId) => props.games.some(g => g.id === apiId);

const addGameToTracker = (rawgGame) => {
  const newGamePayload = {
    id: rawgGame.id,
    name: rawgGame.name,
    coverArt: rawgGame.background_image,
    platform: rawgGame.platforms?.[0]?.platform?.name || 'PC',
    progress: 0,
    status: 'In Progress',
    lastNotes: ''
  };
  emit('update-game', newGamePayload);
  router.push('/');
};
</script>