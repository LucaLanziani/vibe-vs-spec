<script setup>
import { ref } from 'vue'

const isExploding = ref(false)

function handleClick() {
  isExploding.value = true
  setTimeout(() => isExploding.value = false, 1000)
}
</script>

<template>
  <button 
    @click="handleClick"
    class="px-6 py-3 rounded-full font-bold text-white transition-all duration-300 shadow-lg hover:shadow-blue-500/50 hover:scale-110"
    :class="isExploding ? 'bg-red-500 animate-ping' : 'bg-gradient-to-r from-blue-500 to-purple-600'"
  >
    {{ isExploding ? 'BOOM!' : 'Generate Vibe ✨' }}
  </button>
</template>
