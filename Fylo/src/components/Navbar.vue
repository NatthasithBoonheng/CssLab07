<script setup>
defineProps({
  isDarkMode: Boolean
})
defineEmits(['toggle-dark-mode'])
</script>

<template>
  <header class="w-full sticky top-0 z-50 transition-colors duration-300 shadow-sm"
  :class="isDarkMode ? 'bg-fylo-dark-bg' : 'bg-white'">
    <nav class="max-w-7xl mx-auto px-6 py-6 flex justify-between items-center" aria-label="Main Navigation">
      <div>
        <img 
          :src="isDarkMode ? '/src/assets/images/logo-dark-mode.svg' : '/src/assets/images/logo-light-mode.svg'" 
          alt="Fylo Logo" 
          class="h-8 md:h-12 w-auto object-contain"
        />
      </div>
      <div class="lg:flex md:flex items-center gap-6 md:gap-10 hidden">
        <ul class="flex gap-4 md:gap-8 items-center">
          <li><a href="#features" class="nav-link">Features</a></li>
          <li><a href="#faq" class="nav-link">FAQ</a></li>
          <li><a href="#testimonials" class="nav-link">Sign In</a></li>
        </ul>
        <button 
          @click="$emit('toggle-dark-mode')" 
          class="p-2 rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-yellow-400 hover:scale-105 transition-all focus:outline-none focus:ring-2 focus:ring-cyan-400 cursor-pointer"
          :aria-label="isDarkMode ? 'Switch to Light Mode' : 'Switch to Dark Mode'"
        >
          <span v-if="isDarkMode" aria-hidden="true">☀️</span>
          <span v-else aria-hidden="true">🌙</span>
        </button>
      </div>
    </nav>
  </header>
</template>