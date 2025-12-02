<script setup>
import { 
  Plus, MessageSquare, Settings, HelpCircle, Gem, History, Menu, Search
} from 'lucide-vue-next';

defineProps({
  isOpen: { type: Boolean, default: true }
});

const emit = defineEmits(['close', 'new-chat']);
</script>

<template>
  <div>
    <div 
      v-if="isOpen" 
      class="fixed inset-0 bg-black/20 z-20 md:hidden transition-opacity backdrop-blur-[1px]"
      @click="emit('close')"
    ></div>

    <aside 
      :class="[
        'fixed inset-y-0 left-0 z-30 flex flex-col h-full bg-[#f9f9f9] text-gray-700 transition-all duration-300 ease-in-out border-r border-gray-200',
        isOpen ? 'translate-x-0 w-[260px]' : '-translate-x-full w-[260px]',
        'md:relative md:translate-x-0',
        isOpen ? 'md:w-[260px]' : 'md:w-0 md:overflow-hidden'
      ]"
    >
      <!-- HEADER -->
      <div class="px-3 pt-3 pb-2 min-w-[260px]">
        <div class="flex items-center justify-between mb-4">
          <button 
            @click="emit('close')" 
            class="p-2 -ml-2 text-gray-500 hover:bg-gray-200 rounded-md transition-colors"
          >
            <Menu :size="24" />
          </button>
        </div>

        <button 
          @click="emit('new-chat')"
          class="flex items-center justify-between w-full bg-white hover:bg-gray-50 text-gray-700 px-3 py-2.5 rounded-lg transition-all duration-200 border border-gray-200 shadow-sm group"
        >
          <div class="flex items-center gap-3">
            <Plus :size="16" class="text-gray-500" />
            <span class="text-sm font-medium">Đoạn chat mới</span>
          </div>
          <span class="bg-gray-100 p-1 rounded-md"><MessageSquare :size="14" class="text-gray-400"/></span>
        </button>
      </div>

      <!-- CONTENT -->
      <div class="flex-1 overflow-y-auto px-3 py-2 custom-scrollbar min-w-[260px]">
        <div class="mb-6">
          <h3 class="px-3 text-xs font-semibold text-gray-400 mb-2 uppercase tracking-wider">Khám phá</h3>
          <button class="flex items-center gap-3 w-full px-3 py-2 text-sm text-gray-600 hover:bg-gray-200 rounded-lg transition-colors text-left">
            <Gem :size="18" class="text-black" />
            <span>Gem Manager</span>
          </button>
        </div>

        <div>
          <h3 class="px-3 text-xs font-semibold text-gray-400 mb-2 uppercase tracking-wider">Gần đây</h3>
          <!-- Active Item -->
          <button class="flex items-center gap-3 w-full px-3 py-2 text-sm bg-gray-200 text-gray-900 font-medium rounded-lg mb-1 text-left">
            <MessageSquare :size="16" />
            <span class="truncate">Dự án Nuxt 3 Light Mode...</span>
          </button>

          <!-- Inactive Items -->
          <button v-for="i in 5" :key="i" class="flex items-center gap-3 w-full px-3 py-2 text-sm text-gray-600 hover:bg-gray-200 rounded-lg transition-colors text-left">
            <History :size="16" class="shrink-0 text-gray-400" />
            <span class="truncate">Lịch sử chat số {{ i }}...</span>
          </button>
        </div>
      </div>

      <!-- FOOTER -->
      <div class="p-3 border-t border-gray-200 min-w-[260px] bg-[#f9f9f9]">
        <button class="flex items-center gap-3 w-full px-3 py-2 text-sm text-gray-600 hover:bg-gray-200 rounded-lg transition-colors">
          <Settings :size="18" />
          <span>Cài đặt</span>
        </button>
        
        <div class="mt-2 pt-2 border-t border-gray-200 flex items-center gap-2 px-2">
           <div class="w-8 h-8 rounded-full bg-blue-600 text-white flex items-center justify-center font-bold text-xs">US</div>
           <div class="text-xs font-medium text-gray-700">User Account</div>
        </div>
      </div>
    </aside>
  </div>
</template>

<style scoped>
/* Scrollbar sáng */
.custom-scrollbar::-webkit-scrollbar { width: 5px; }
.custom-scrollbar::-webkit-scrollbar-thumb { background: #d1d5db; border-radius: 10px; }
.custom-scrollbar::-webkit-scrollbar-thumb:hover { background: #9ca3af; }
</style>