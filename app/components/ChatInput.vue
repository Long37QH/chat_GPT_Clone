<script setup>
import { ref, onMounted } from 'vue';
import { Send } from 'lucide-vue-next';

const props = defineProps({ loading: Boolean });
const emit = defineEmits(['send']);
const messageInput = ref(null);
const userMessage = ref('');

const handleSend = () => {
  if (!userMessage.value.trim() || props.loading) return;
  emit('send', userMessage.value);
  userMessage.value = '';
  if (messageInput.value) messageInput.value.style.height = '24px';
};

const adjustHeight = (e) => {
  e.target.style.height = 'auto';
  e.target.style.height = `${e.target.scrollHeight}px`;
};

onMounted(() => messageInput.value?.focus());
defineExpose({ focus: () => messageInput.value?.focus() });
</script>

<template>
  <div class="absolute bottom-0 left-0 w-full bg-gradient-to-t from-white via-white to-transparent pt-10 pb-6 px-4">
    <div class="max-w-3xl mx-auto w-full">
      <div class="relative flex items-end w-full p-3 bg-white rounded-xl shadow-[0_0_15px_rgba(0,0,0,0.1)] border border-gray-200 focus-within:ring-1 focus-within:ring-black/10 focus-within:border-black/10 overflow-hidden">
        <textarea 
          ref="messageInput"
          v-model="userMessage"
          @keydown.enter.exact.prevent="handleSend"
          @input="adjustHeight"
          placeholder="Gửi tin nhắn..." 
          class="w-full bg-transparent text-gray-800 placeholder-gray-400 focus:outline-none resize-none m-0 max-h-[200px] py-2 pl-1 pr-10 text-base custom-scrollbar"
          style="min-height: 24px; height: 24px;"
          rows="1"
        ></textarea>
        
        <button 
          @click="handleSend"
          :disabled="!userMessage.trim() || loading"
          class="absolute right-3 bottom-3 p-1.5 rounded-md text-gray-400 hover:bg-[#19c37d] hover:text-white disabled:hover:bg-transparent disabled:hover:text-gray-300 disabled:opacity-40 transition-all duration-200"
        >
          <Send :size="18" />
        </button>
      </div>

      <div class="text-center pt-3">
        <span class="text-[11px] text-gray-400">
          NuxtGPT có thể mắc lỗi. Hãy kiểm tra thông tin quan trọng.
        </span>
      </div>
    </div>
  </div>
</template>

<style scoped>
textarea { scrollbar-width: none; -ms-overflow-style: none; }
textarea::-webkit-scrollbar { display: none; }
</style>