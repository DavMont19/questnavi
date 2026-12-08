<template>
  <form @submit.prevent="handleSubmit" class="w-full flex gap-3 max-w-2xl">
    <div class="relative flex-1">
      <input 
        v-model="query"
        type="text" 
        placeholder="Type a game title (e.g., Persona 3 Reload, Elden Ring)..." 
        class="w-full bg-slate-950 text-sm text-slate-100 placeholder-slate-500 border border-slate-700/80 rounded-lg pl-4 pr-10 py-3 focus:outline-none focus:border-indigo-500 transition-colors"
      />
      <span v-if="loading" class="absolute right-3 top-3.5 text-xs text-indigo-400 font-mono animate-pulse">Syncing...</span>
    </div>
    <button 
      type="submit"
      class="bg-indigo-600 hover:bg-indigo-500 text-white font-semibold text-sm px-6 py-3 rounded-lg transition-colors flex items-center gap-2 shadow-lg shadow-indigo-600/10 cursor-pointer"
    >
      <span>🔎</span> Search
    </button>
  </form>
</template>

<script setup>
import { ref } from 'vue';

defineProps({ loading: Boolean });
const emit = defineEmits(['search']);
const query = ref('');

const handleSubmit = () => {
  if (query.value.trim()) {
    emit('search', query.value);
  }
};
</script>