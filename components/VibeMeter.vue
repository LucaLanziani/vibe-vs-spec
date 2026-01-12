<script setup lang="ts">
import { ref, computed } from 'vue'

const sliderValue = ref(50)

const label = computed(() => {
  if (sliderValue.value < 20) return "Legacy Enterprise 🏦"
  if (sliderValue.value < 45) return "Strict SDD 📐"
  if (sliderValue.value < 65) return "Balanced Hybrid ⚖️"
  if (sliderValue.value < 90) return "Vibe Coding ✨"
  return "Pure Chaos 🔥"
})

const color = computed(() => {
  if (sliderValue.value < 50) return 'text-blue-500'
  return 'text-orange-500'
})
</script>

<template>
  <div class="p-6 border border-gray-500 rounded-xl bg-gray-900 bg-opacity-50 text-center max-w-lg mx-auto">
    <h3 class="mb-4 text-xl font-bold">What's your current workflow?</h3>
    
    <input 
      type="range" 
      min="0" 
      max="100" 
      v-model="sliderValue" 
      class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer dark:bg-gray-700"
    />
    
    <div class="mt-6 text-3xl font-bold transition-all duration-300" :class="color">
      {{ label }}
    </div>
    
    <div class="mt-2 text-sm text-gray-400">
      {{ sliderValue }}% Vibe
    </div>
  </div>
</template>
