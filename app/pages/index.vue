<script setup>
import { ref, nextTick, onMounted, onUnmounted } from 'vue';
import { Menu, SquarePen } from 'lucide-vue-next';

// --- State ---
const showSidebar = ref(true); 
const chatContainer = ref(null);
const chatInputRef = ref(null);
const isGenerating = ref(false);

// --- Responsive Logic (Tự động đóng/mở sidebar) ---
const handleResize = () => {
  if (window.innerWidth < 768) {
    // Nếu màn hình nhỏ (Mobile), tự động đóng sidebar
    showSidebar.value = false;
  } else {
    // Nếu màn hình lớn (Desktop), tự động mở sidebar
    showSidebar.value = true;
  }
};

onMounted(() => {
  // Kiểm tra ngay khi load trang
  handleResize();
  // Lắng nghe sự kiện resize
  window.addEventListener('resize', handleResize);
});

onUnmounted(() => {
  // Gỡ bỏ sự kiện khi rời trang để tránh rò rỉ bộ nhớ
  window.removeEventListener('resize', handleResize);
});

// --- Chat Logic ---
const conversations = ref([]);

const handleSendMessage = async (messageText) => {
  if (isGenerating.value) return;
  conversations.value.push({ id: Date.now(), role: 'user', content: messageText });
  await scrollToBottom();
  isGenerating.value = true;
  
  setTimeout(async () => {
    conversations.value.push({
      id: Date.now() + 1,
      role: 'assistant',
      content: "Giao diện đã tối ưu Responsive! Thử kéo giãn trình duyệt để xem Sidebar tự động đóng mở nhé."
    });
    isGenerating.value = false;
    await scrollToBottom();
  }, 1000);
};

const scrollToBottom = async () => {
  await nextTick();
  if (chatContainer.value) chatContainer.value.scrollTop = chatContainer.value.scrollHeight;
};

const startNewChat = () => {
  conversations.value = [];
  // Nếu đang ở mobile thì đóng sidebar sau khi bấm New Chat
  if (window.innerWidth < 768) showSidebar.value = false;
  nextTick(() => chatInputRef.value?.focus());
};
</script>

<template>
  <div class="flex h-screen bg-white text-gray-800 font-sans overflow-hidden">
    
    <!-- Sidebar -->
    <ChatSidebar :is-open="showSidebar" @close="showSidebar = false" @new-chat="startNewChat" />

    <main class="flex-1 flex flex-col relative h-full bg-white">
      
      <!-- DESKTOP TOP BAR -->
      <div class="absolute top-0 left-0 right-0 p-3 z-10 flex items-center justify-between pointer-events-none">
        <!-- Nút Mở Sidebar (Chỉ hiện khi Desktop + Sidebar đang đóng) -->
        <div class="pointer-events-auto">
          <button 
            v-if="!showSidebar"
            @click="showSidebar = true"
            class="hidden md:flex p-2 text-gray-500 hover:bg-gray-100 rounded-md transition-colors"
            title="Mở thanh bên"
          >
            <Menu :size="24" />
          </button>
        </div>
        
        <!-- Nút New Chat Shortcut -->
        <div class="pointer-events-auto">
          <button 
            @click="startNewChat" 
            class="hidden md:flex p-2 text-gray-500 hover:bg-gray-100 rounded-md transition-colors"
            title="Đoạn chat mới"
          >
             <SquarePen :size="20"/>
          </button>
        </div>
      </div>

      <!-- MOBILE HEADER -->
      <header class="flex items-center justify-between p-3 md:hidden bg-white border-b border-gray-100 z-10">
        <button @click="showSidebar = !showSidebar" class="p-2 text-gray-600 hover:bg-gray-100 rounded-md">
          <Menu :size="24" />
        </button>
        <span class="font-semibold text-gray-700">NuxtGPT</span>
        <button @click="startNewChat" class="p-2 text-gray-600 hover:bg-gray-100 rounded-md">
          <SquarePen :size="20" />
        </button>
      </header>

      <!-- Chat Container -->
      <div ref="chatContainer" class="flex-1 overflow-y-auto w-full scroll-smooth">
        <div class="flex flex-col min-h-full">
          <WelcomeScreen v-if="conversations.length === 0" @suggestion-click="handleSendMessage" />
          <div v-else class="flex flex-col pb-32 md:pb-40 pt-16 md:pt-14">
            <ChatMessage 
              v-for="(msg, index) in conversations" 
              :key="msg.id"
              :message="msg"
              :is-generating="isGenerating"
              :is-last="index === conversations.length - 1"
            />
          </div>
        </div>
      </div>

      <ChatInput ref="chatInputRef" :loading="isGenerating" @send="handleSendMessage" />

    </main>
  </div>
</template>