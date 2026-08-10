<template>
    <header class="w-full bg-white/80 backdrop-blur-md border-b border-green-100 px-4 py-3 flex items-center justify-between gap-3 shadow-sm rounded-xl">
        <div class="flex items-center gap-2">
            <span class="text-2xl leading-none" aria-hidden="true">🛒</span>
            <h1 class="text-base font-bold tracking-tight text-green-900">Shopping Share</h1>
        </div>
        <div class="flex items-center gap-2">
            <!-- 一覧タブのみ表示 -->
            <button 
                v-if="activeTab === 'list'"
                @click="$emit('copy-link')"
                class="text-sm font-semibold text-green-600 hover:bg-green-50 px-3 py-1.5 rounded-lg transition cursor-pointer border border-green-100 bg-transparent"
            >
                🔗 リンクコピー
            </button>
        </div>
        <!-- 一覧タブ以外非表示 -->
        <button 
            v-if="activeTab !== 'list'"
            @click="$emit('logout')" 
            class="text-sm text-red-500 hover:underline cursor-pointer bg-transparent border-none"
        >
            ログアウト
        </button>
    </header>
</template>

<script setup>
defineProps({
    activeTab: {
        type: String,
        default: 'list'
    }
})

// =======================
// ログアウト リンクコピー
// =======================
defineEmits(['logout', 'copy-link'])
</script>