html
<template>
  <div class="min-h-screen bg-slate-900 text-slate-100 font-sans">

    <header class="bg-slate-950 border-b border-slate-800 sticky top-0 z-50">
      <div class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <div class="flex items-center">
          <span class="text-2xl">🗺️</span>
          <h1 class="ml-2 text-xl font-bold tracking-wider text-indigo-400 font-mono">QuestNavi</h1>
        </div>
        <nav class="flex items-center">
          <router-link to="/" class="text-slate-300 hover:text-indigo-400 text-sm uppercase tracking-wider font-medium" active-class="text-indigo-400 font-bold">Dashboard</router-link>
          <router-link to="/search" class="ml-6 text-slate-300 hover:text-indigo-400 text-sm uppercase tracking-wider font-medium" active-class="text-indigo-400 font-bold">Find Games</router-link>
          <router-link to="/archive" class="ml-6 text-slate-300 hover:text-indigo-400 text-sm uppercase tracking-wider font-medium" active-class="text-indigo-400 font-bold">Archive</router-link>
        </nav>
      </div>
    </header>

  
    <main class="max-w-7xl mx-auto px-4 py-8">
      <router-view :games="masterGamesList" @update-game="handleGameUpdate" />
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';

const masterGamesList = ref([]);


onMounted(() => {
  const savedData = localStorage.getItem('questnavi_master_data');
  if (savedData) {
    masterGamesList.value = JSON.parse(savedData);
  }
});


watch(masterGamesList, (newList) => {
  localStorage.setItem('questnavi_master_data', JSON.stringify(newList));
}, { deep: true });


const handleGameUpdate = (updatedGame) => {
  const index = masterGamesList.value.findIndex(g => g.id === updatedGame.id);
  if (index !== -1) {
    masterGamesList.value[index] = updatedGame;
  } else {
    masterGamesList.value.push(updatedGame);
  }
};
</script>