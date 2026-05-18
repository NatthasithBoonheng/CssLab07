<script setup>
import { ref } from 'vue'

defineProps({
  question: String,
  answer: String,
  index: Number,
  isDarkMode: Boolean
})

const isOpen = ref(false)

const toggleOpen = () => {
  isOpen.value = !isOpen.value
}
</script>

<template>
  <li
    class="pb-4 transition-colors duration-300"
    :class="
      isDarkMode
        ? 'border-b border-slate-800'
        : 'border-b border-slate-200'
    "
  >
    <button
      @click="toggleOpen"
      class="w-full flex justify-between items-center text-left py-3 font-semibold transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-cyan-400 rounded-lg px-2 cursor-pointer"
      :class="
        isDarkMode
          ? 'text-white hover:text-cyan-400'
          : 'text-slate-900 hover:text-cyan-500'
      "
      :aria-expanded="isOpen"
      :aria-controls="`faq-answer-${index}`"
    >
      <span>{{ question }}</span>

      <span
        class="text-xs transform transition-transform duration-200"
        :class="{ 'rotate-180': isOpen }"
        aria-hidden="true"
      >
        🔽
      </span>
    </button>

    <div
      :id="`faq-answer-${index}`"
      v-show="isOpen"
      class="mt-2 px-2 text-sm md:text-base leading-relaxed transition-colors duration-300"
      :class="
        isDarkMode
          ? 'text-slate-300'
          : 'text-slate-600'
      "
    >
      {{ answer }}
    </div>
  </li>
</template>