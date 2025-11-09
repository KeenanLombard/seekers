<template>
  <div class="min-h-screen flex flex-col bg-gradient-to-b from-blue-50 to-white text-gray-800">
    <!-- Navbar -->
    <header class="border-b border-gray-200 bg-white/80 backdrop-blur-md sticky top-0 z-50">
      <nav class="max-w-6xl mx-auto flex items-center justify-between p-4">
        <!-- Brand -->
        <NuxtLink
          to="/"
          class="text-lg font-semibold text-blue-700 hover:text-blue-800 transition"
        >
          My Time
        </NuxtLink>

        <!-- Desktop Links -->
        <div class="hidden md:flex space-x-6 text-sm">
          <NuxtLink to="/" class="hover:text-blue-700 transition">Home</NuxtLink>
          <NuxtLink to="/journal" class="hover:text-blue-700 transition">Journal</NuxtLink>
          <NuxtLink to="/reflections" class="hover:text-blue-700 transition">Reflections</NuxtLink>
          <NuxtLink to="/settings" class="hover:text-blue-700 transition">Settings</NuxtLink>
        </div>

        <!-- Mobile Menu Button -->
        <button @click="toggleMenu" class="md:hidden p-2 rounded-lg hover:bg-blue-100 transition">
          <svg
            v-if="!menuOpen"
            xmlns="http://www.w3.org/2000/svg"
            class="h-6 w-6 text-blue-700"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
          >
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg
            v-else
            xmlns="http://www.w3.org/2000/svg"
            class="h-6 w-6 text-blue-700"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
          >
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition name="slide-fade">
        <div
          v-if="menuOpen"
          class="md:hidden bg-white border-t border-gray-200 flex flex-col space-y-3 py-4 px-6 text-sm shadow-md"
        >
          <NuxtLink @click="closeMenu" to="/" class="hover:text-blue-700 transition">Home</NuxtLink>
          <NuxtLink @click="closeMenu" to="/journal" class="hover:text-blue-700 transition">Journal</NuxtLink>
          <NuxtLink @click="closeMenu" to="/reflections" class="hover:text-blue-700 transition">Reflections</NuxtLink>
          <NuxtLink @click="closeMenu" to="/settings" class="hover:text-blue-700 transition">Settings</NuxtLink>
        </div>
      </transition>
    </header>

    <!-- Page Content -->
    <main class="flex-1 p-6 md:p-10">
      <slot />
    </main>

    <!-- Footer -->
    <footer class="text-center text-xs text-gray-500 py-4 border-t border-gray-200">
      © {{ new Date().getFullYear() }} My Time with God — A daily walk journal
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)
const toggleMenu = () => (menuOpen.value = !menuOpen.value)
const closeMenu = () => (menuOpen.value = false)
</script>

<style>
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.3s ease;
}
.slide-fade-enter-from,
.slide-fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
