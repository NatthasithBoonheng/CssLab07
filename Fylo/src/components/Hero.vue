<script setup>
defineProps({
  isDarkMode: Boolean
})
</script>

<template>
  <section
    class="relative pt-10 pb-64 px-6 text-center transition-colors duration-300 overflow-hidden"
    :class="isDarkMode ? 'bg-fylo-dark-hero' : 'bg-white'"
  >

    <!-- Content -->
    <div
      class="relative z-10 max-w-4xl mx-auto flex flex-col items-center"
    >

      <div class="mb-8 max-w-2xl w-full">
        <img
          src="/src/assets/images/illustration-intro.png"
          alt="Hero"
          class="w-full h-auto object-contain mx-auto"
        />
      </div>

      <h1
        class="text-3xl md:text-4xl lg:text-5xl font-bold tracking-tight leading-tight max-w-3xl transition-colors duration-300"
        :class="isDarkMode ? 'text-white' : 'text-slate-900'"
      >
        All your files in one secure location, accessible anywhere.
      </h1>

      <p
        class="mt-6 text-base md:text-lg max-w-2xl leading-relaxed transition-colors duration-300"
        :class="isDarkMode ? 'text-slate-300' : 'text-slate-600'"
      >
        Fylo stores all your most important files in one secure location.
        Access them wherever you need, share and collaborate with friends,
        family, and co-workers.
      </p>

      <button class="mt-8 btn-accent px-12 py-4 text-lg">
        Get Started
      </button>

    </div>

    <!-- Curvy Background -->
    <div
      class="absolute bottom-0 left-0 w-full pointer-events-none z-0"
    >
      <img
        :src="
          isDarkMode
            ? '/src/assets/images/bg-curvy-dark-mode.svg'
            : '/src/assets/images/bg-curvy-light-mode.svg'
        "
        class="w-full h-auto object-cover"
        alt=""
      />
    </div>

  </section>
</template>