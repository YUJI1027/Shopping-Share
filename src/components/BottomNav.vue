<template>
    <nav class="fixed bottom-0 left-0 right-0 z-[999] bg-white border-t border-gray-100 shadow-lg">
        <div class="max-w-2xl mx-auto flex items-stretch h-16">

            <!-- 一覧 -->
            <button 
                @click="$emit('tab-change', 'list')"
                class="flex-1 flex flex-col items-center justify-center gap-0.5 cursor-pointer bg-transparent border-none transition"
                :class="activeTab === 'list' ? 'text-green-600' : 'text-gray-400'"
            >
                <span class="text-xl leading-none">🛒</span>
                <span class="text-xs font-medium">一覧</span>
            </button>

            <!-- 通知 -->
            <button 
                @click="$emit('tab-change', 'notification')"
                class="flex-1 flex flex-col items-center justify-center gap-0.5 cursor-pointer bg-transparent border-none transition relative"
                :class="activeTab === 'notification' ? 'text-green-600' : 'text-gray-400'"
            >
                <span class="text-xl leading-none">🔔</span>
                <span 
                    v-if="hasUnread"
                    class="absolute top-2 right-6 w-2.5 h-2.5 bg-red-500 rounded-full ring-2 ring-white"
                ></span>
                <span class="text-xs font-medium">通知</span>
            </button>

            <!-- 設定 -->
            <button 
                @click="$emit('tab-change', 'settings')"
                class="flex-1 flex flex-col items-center justify-center gap-0.5 cursor-pointer bg-transparent  border-none transition"
                :class="activeTab === 'settings' ? 'text-green-600' : 'text-gray-400'"
            >
                <span class="text-xl leading-none">⚙️</span>
                <span class="text-xs font-medium">設定</span>
            </button>
        </div>
    </nav>
</template>

<script setup>
// ================
// 
// ================
defineProps({
    activeTab: {
        type: String,
        default: 'list'
    },
    hasUnread: {
        type: Boolean,
        default: false
    }
})

// ================
// 
// ================
defineEmits(['tab-change'])
</script>