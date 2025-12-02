<script setup>
import { Bot } from 'lucide-vue-next';
defineEmits(['suggestion-click']);
</script>

<template>
  <div class="flex-1 flex flex-col items-center justify-center text-center px-4 pb-32">
    <div class="bg-gray-100 p-4 rounded-full mb-6">
      <Bot :size="48" class="text-gray-600" />
    </div>
    <h2 class="text-2xl font-semibold mb-2 text-gray-800">NuxtGPT</h2>
    <p class="text-sm text-gray-500 mb-8">Giao diện sáng sủa, dễ đọc</p>
    
    <div class="grid grid-cols-1 md:grid-cols-2 gap-3 max-w-2xl w-full">
      <button 
        @click="$emit('suggestion-click', 'Viết code Python Hello World?')" 
        class="bg-white hover:bg-gray-50 p-4 rounded-xl text-sm text-gray-600 text-left transition-colors border border-gray-200 shadow-sm"
      >
        "Viết code Python Hello World?" →
      </button>
      <button 
        @click="$emit('suggestion-click', 'Làm sao để center div?')" 
        class="bg-white hover:bg-gray-50 p-4 rounded-xl text-sm text-gray-600 text-left transition-colors border border-gray-200 shadow-sm"
      >
        "Làm sao để center div?" →
      </button>
    </div>
  </div>
</template>