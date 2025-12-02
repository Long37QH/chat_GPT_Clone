<script setup>
import { User, Bot } from 'lucide-vue-next';

const props = defineProps({
  message: { type: Object, required: true },
  isGenerating: Boolean,
  isLast: Boolean
});

const isAssistant = props.message.role === 'assistant';
</script>

<template>
  <div 
    :class="[
      'w-full py-8 border-b border-black/5',
      isAssistant ? 'bg-[#f7f7f8]' : 'bg-white'
    ]"
  >
    <div class="max-w-3xl mx-auto flex gap-5 px-4 md:px-0 text-gray-800 text-[16px] leading-7">
      <!-- Avatar -->
      <div class="flex-shrink-0 flex flex-col relative items-end">
        <div 
          class="w-8 h-8 rounded-sm flex items-center justify-center border"
          :class="isAssistant ? 'bg-[#19c37d] border-[#19c37d]' : 'bg-white border-gray-200'"
        >
          <Bot v-if="isAssistant" :size="20" class="text-white" />
          <User v-else :size="20" class="text-gray-500" />
        </div>
      </div>
      
      <!-- Content -->
      <div class="relative flex-1 overflow-hidden">
        <div class="prose prose-slate max-w-none whitespace-pre-wrap break-words">
          {{ message.content }}
          <span v-if="isGenerating && isLast && isAssistant" class="inline-block w-2 h-5 ml-1 align-middle bg-black animate-pulse"></span>
        </div>
      </div>
    </div>
  </div>
</template>