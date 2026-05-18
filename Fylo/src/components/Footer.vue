<script setup>
defineProps({
  isDarkMode: Boolean
})
</script>

<template>
  <footer
    class="pt-40 pb-12 px-6 transition-colors duration-300"
    :class="isDarkMode ? 'bg-fylo-dark-footer text-slate-300' : 'bg-slate-900 text-slate-300'"
  >
    <div
      class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 lg:gap-8"
    >

      <div class="space-y-6 lg:col-span-1">

        <img
          :src="
            '/src/assets/images/logo-dark-mode.svg'"
          alt="Fylo Logo"
          class="h-8 w-auto object-contain"
        />

        <div class="flex items-start gap-4">
          <img
            src="/src/assets/images/icon-location.svg"
            alt=""
            class="w-5 h-5 mt-1 shrink-0"
          />

          <p class="text-sm leading-relaxed">
            Lorem ipsum dolor sit amet, consectetur adipiscing elit...
          </p>
        </div>
      </div>

      <div class="space-y-4">

        <div class="flex items-center gap-4">
          <img
            src="/src/assets/images/icon-phone.svg"
            alt=""
            class="w-5 h-5 shrink-0"
          />

          <span class="text-sm">+1-543-123-4567</span>
        </div>

        <div class="flex items-center gap-4">
          <img
            src="/src/assets/images/icon-email.svg"
            alt=""
            class="w-5 h-5 shrink-0"
          />

          <span class="text-sm">example@fylo.com</span>
        </div>

      </div>

      <div class="grid grid-cols-2 gap-6">

        <ul class="space-y-3 text-sm">
          <li>
            <a href="#" class="hover:text-cyan-400 transition-colors">
              About Us
            </a>
          </li>

          <li>
            <a href="#" class="hover:text-cyan-400 transition-colors">
              Jobs
            </a>
          </li>

          <li>
            <a href="#" class="hover:text-cyan-400 transition-colors">
              Press
            </a>
          </li>

          <li>
            <a href="#" class="hover:text-cyan-400 transition-colors">
              Blog
            </a>
          </li>
        </ul>

        <ul class="space-y-3 text-sm">
          <li>
            <a href="#" class="hover:text-cyan-400 transition-colors">
              Contact Us
            </a>
          </li>

          <li>
            <a href="#" class="hover:text-cyan-400 transition-colors">
              Terms
            </a>
          </li>

          <li>
            <a href="#" class="hover:text-cyan-400 transition-colors">
              Privacy
            </a>
          </li>
        </ul>

      </div>

      <div class="flex justify-center md:justify-start gap-4 items-start">

        <a
          href="#"
          class="w-10 h-10 rounded-full border flex items-center justify-center transition-all font-bold"
          :class="
            isDarkMode
              ? 'border-slate-600 hover:text-cyan-400 hover:border-cyan-400'
              : 'border-slate-500 hover:text-cyan-400 hover:border-cyan-400'
          "
        >
          f
        </a>

        <a
          href="#"
          class="w-10 h-10 rounded-full border flex items-center justify-center transition-all font-bold"
          :class="
            isDarkMode
              ? 'border-slate-600 hover:text-cyan-400 hover:border-cyan-400'
              : 'border-slate-500 hover:text-cyan-400 hover:border-cyan-400'
          "
        >
          t
        </a>

        <a
          href="#"
          class="w-10 h-10 rounded-full border flex items-center justify-center transition-all font-bold"
          :class="
            isDarkMode
              ? 'border-slate-600 hover:text-cyan-400 hover:border-cyan-400'
              : 'border-slate-500 hover:text-cyan-400 hover:border-cyan-400'
          "
        >
          i
        </a>

      </div>
    </div>

    <div
      class="mt-12 pt-6 border-t text-center text-xs transition-colors duration-300"
      :class="
        isDarkMode
          ? 'border-slate-800 text-slate-500'
          : 'border-slate-700 text-slate-400'
      "
    >
      &copy; 2026 Fylo. All rights reserved. INT250 Lab#7 Project.
    </div>
  </footer>
</template>