<script setup>
import { ref, onMounted } from 'vue'
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import Features from './components/Features.vue'
import Productive from './components/Productive.vue'
import FAQ from './components/FAQ.vue'
import Testimonial from './components/Testimonial.vue'
import EarlyAccess from './components/EarlyAccess.vue'
import Footer from './components/Footer.vue'

const isDarkMode = ref(false)
const toggleDarkMode = () => {
  isDarkMode.value = !isDarkMode.value
  if (isDarkMode.value) {
    document.documentElement.classList.add('dark')
    localStorage.setItem('theme', 'dark')
  } else {
    document.documentElement.classList.remove('dark')
    localStorage.setItem('theme', 'light')
  }
}
onMounted(() => {
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme === 'dark' || (!savedTheme && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
    isDarkMode.value = true
    document.documentElement.classList.add('dark')
  } else {
    document.documentElement.classList.remove('dark')
  }
})
</script>
<template>
  <div
    class="min-h-screen transition-colors duration-300"
    :class="isDarkMode ? 'bg-fylo-dark-bg' : 'bg-white'">
    <Navbar
      :isDarkMode="isDarkMode"
      @toggle-dark-mode="toggleDarkMode"
    />
    <main>
      <Hero :isDarkMode="isDarkMode" />
      <Features :isDarkMode="isDarkMode" />
      <Productive :isDarkMode="isDarkMode" />
      <FAQ :isDarkMode="isDarkMode" />
      <Testimonial :isDarkMode="isDarkMode" />
      <EarlyAccess :isDarkMode="isDarkMode" />
    </main>
    <Footer :isDarkMode="isDarkMode" />
  </div>
</template>