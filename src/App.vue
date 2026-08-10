<template>
  <div class="flex flex-col min-h-screen">
    <router-view />
    <AppFooter v-if="!isHome" />
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import AppFooter from './components/AppFooter.vue'

const route = useRoute()

const isHome = computed(() => route.path === '/home')
</script>