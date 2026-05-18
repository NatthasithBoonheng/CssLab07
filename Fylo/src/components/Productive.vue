<script setup>
defineProps({
  isDarkMode: Boolean
})
</script>

<template>
  <section
    class="py-20 transition-colors duration-300"
    :class="isDarkMode ? 'bg-fylo-dark-bg' : 'bg-white'"
  >
    <div
      class="max-w-7xl mx-auto px-6 grid grid-cols-1 md:grid-cols-2 gap-12 items-center"
    >

      <div class="w-full max-w-md md:max-w-full mx-auto">
        <img
          src="/src/assets/images/illustration-stay-productive.png"
          alt="Illustration showing collaborative productivity"
          class="w-full h-auto"
        />
      </div>

      <div class="space-y-6">

        <h2
          class="text-2xl md:text-4xl font-bold leading-tight transition-colors duration-300"
          :class="isDarkMode ? 'text-white' : 'text-slate-900'"
        >
          Stay productive,
          <br class="hidden md:inline" />
          wherever you are
        </h2>

        <div
          class="space-y-4 text-base md:text-lg leading-relaxed transition-colors duration-300"
          :class="isDarkMode ? 'text-slate-300' : 'text-slate-600'"
        >
          <p>
            Never let location be an issue when accessing your files.
            Fylo has you covered for all of your file storage needs.
          </p>

          <p>
            Securely share files and folders with friends, family and
            colleagues for live collaboration. No email attachments required.
          </p>
        </div>

        <div class="pt-2">
          <a
            href="#"
            class="inline-flex items-center gap-2 pb-1 border-b-2 transition-all font-medium focus:outline-none focus:ring-2 focus:ring-cyan-400 rounded-sm"
            :class="
              isDarkMode
                ? 'text-cyan-400 border-cyan-400 hover:text-cyan-300'
                : 'text-cyan-500 border-cyan-500 hover:text-cyan-600'
            "
          >
            See how Fylo works

            <img
              src="/src/assets/images/icon-arrow.svg"
              alt=""
              class="w-5 h-5"
              aria-hidden="true"
            />
          </a>
        </div>

      </div>
    </div>
  </section>
</template>