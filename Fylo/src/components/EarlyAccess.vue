<script setup>
import { ref } from 'vue'

defineProps({
  isDarkMode: Boolean
})

const email = ref('')
const errorMessage = ref('')

const handleSubscribe = () => {
  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

  if (!email.value) {
    errorMessage.value = 'Email address is required.'
  } else if (!emailPattern.test(email.value)) {
    errorMessage.value = 'Please enter a valid email address.'
  } else {
    errorMessage.value = ''
    alert('Success!')
    email.value = ''
  }
}
</script>

<template>
  <section
    class="transition-colors duration-300 px-6 relative z-20"
    :class="isDarkMode ? 'bg-fylo-dark-bg' : 'bg-white'"
  >
    <div class="max-w-4xl mx-auto translate-y-24">

      <div
        class="p-8 md:p-12 rounded-xl text-center transition-colors duration-300"
        :class="
          isDarkMode
            ? 'bg-fylo-dark-hero shadow-none border border-transparent'
            : 'bg-white shadow-2xl border border-slate-100'
        "
      >
        <h2
          class="text-2xl md:text-3xl font-bold transition-colors duration-300"
          :class="isDarkMode ? 'text-white' : 'text-slate-900'"
        >
          Get early access today
        </h2>

        <p
          class="mt-4 text-sm md:text-base max-w-2xl mx-auto transition-colors duration-300"
          :class="isDarkMode ? 'text-slate-400' : 'text-slate-600'"
        >
          It only takes a minute to sign up...
        </p>

        <form
          @submit.prevent="handleSubscribe"
          class="mt-8 flex flex-col md:flex-row gap-4 max-w-2xl mx-auto"
          novalidate
        >
          <div class="flex-1 text-left">

            <input
              v-model="email"
              type="email"
              placeholder="email@example.com"
              class="w-full px-6 py-3 rounded-full focus:outline-none focus:ring-2 focus:ring-cyan-400 transition-colors duration-300"
              :class="
                isDarkMode
                  ? 'bg-slate-100 text-slate-900 border border-transparent'
                  : 'bg-white text-slate-900 border border-slate-300'
              "
            />

            <p
              v-if="errorMessage"
              class="text-red-500 text-xs font-semibold mt-2 ml-4"
            >
              {{ errorMessage }}
            </p>

          </div>

          <button
            type="submit"
            class="btn-accent whitespace-nowrap h-12 flex items-center justify-center px-8"
          >
            Get Started For Free
          </button>
        </form>
      </div>

    </div>
  </section>
</template>