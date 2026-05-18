<script setup>
defineProps({
  isDarkMode: Boolean
})

const features = [
  {
    icon: 'icon-access-anywhere.svg',
    title: 'Access your files from anywhere',
    desc: 'The ability to use a smartphone, tablet, or computer to access your files means you can convert your files wherever you go.'
  },
  {
    icon: 'icon-security.svg',
    title: 'Security you can trust',
    desc: '2-factor authentication and user-controlled encryption are just a couple of the security features we allow to help secure your files.'
  },
  {
    icon: 'icon-collaboration.svg',
    title: 'Real-time collaboration',
    desc: 'Securely share files and folders with friends, family and colleagues for live collaboration. No email attachments required.'
  },
  {
    icon: 'icon-any-file.svg',
    title: 'Any file, anywhere',
    desc: 'Whether you are sharing holidays photos or work documents, Fylo has you covered allowing for all file types to be securely stored.'
  }
]

const getImageUrl = (name) =>
  new URL(`../assets/images/${name}`, import.meta.url).href
</script>

<template>
  <section
    id="features"
    class="py-20 transition-colors duration-300 px-6 relative z-10"
    :class="isDarkMode ? 'bg-fylo-dark-bg' : 'bg-slate-50'"
  >
    <div
      class="max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-x-16 gap-y-16"
    >
      <div
        v-for="(item, index) in features"
        :key="index"
        class="feature-card"
      >
        <div class="h-20 flex items-center justify-center mb-6">
          <img
            :src="getImageUrl(item.icon)"
            :alt="item.title + ' Icon'"
            class="max-h-full object-contain"
          />
        </div>

        <h2
          class="text-xl font-bold mb-3 transition-colors duration-300"
          :class="isDarkMode ? 'text-white' : 'text-slate-900'"
        >
          {{ item.title }}
        </h2>

        <p
          class="text-sm md:text-base leading-relaxed transition-colors duration-300"
          :class="isDarkMode ? 'text-slate-300' : 'text-slate-600'"
        >
          {{ item.desc }}
        </p>
      </div>
    </div>
  </section>
</template>