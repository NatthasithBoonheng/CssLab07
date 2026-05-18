<script setup>
defineProps({
  isDarkMode: Boolean
})

const testimonials = [
  {
    quote:
      'Fylo has improved our team productivity by an order of magnitude. Since switching, our team has become a well-oiled collaboration machine.',
    avatar: 'profile-1.jpg',
    name: 'Satish Patel',
    role: 'Founder & CEO, Huddle'
  },
  {
    quote:
      'Fylo has improved our team productivity by an order of magnitude. Since switching, our team has become a well-oiled collaboration machine.',
    avatar: 'profile-2.jpg',
    name: 'Bruce McKenzie',
    role: 'Founder & CEO, Huddle'
  },
  {
    quote:
      'Fylo has improved our team productivity by an order of magnitude. Since switching, our team has become a well-oiled collaboration machine.',
    avatar: 'profile-3.jpg',
    name: 'Iva Boyd',
    role: 'Founder & CEO, Huddle'
  }
]

const getImageUrl = (name) =>
  new URL(`../assets/images/${name}`, import.meta.url).href
</script>

<template>
  <section
    id="testimonials"
    class="py-20 transition-colors duration-300 px-6 relative"
    :class="isDarkMode ? 'bg-fylo-dark-bg' : 'bg-white'"
  >
    <div class="max-w-6xl mx-auto relative">

      <img
        src="/src/assets/images/bg-quotes.png"
        alt=""
        class="absolute -top-8 left-2 w-12 opacity-80 z-0 pointer-events-none"
        aria-hidden="true"
      />

      <div
        class="grid grid-cols-1 lg:grid-cols-3 gap-8 relative z-10"
      >
        <div
          v-for="(user, index) in testimonials"
          :key="index"
          class="p-8 rounded-lg transition-colors duration-300 flex flex-col justify-between"
          :class="
            isDarkMode
              ? 'bg-fylo-dark-card shadow-none'
              : 'bg-slate-50 shadow-lg border border-slate-100'
          "
        >

          <p
            class="text-sm md:text-base leading-relaxed mb-6 transition-colors duration-300"
            :class="
              isDarkMode
                ? 'text-slate-200'
                : 'text-slate-600'
            "
          >
            “{{ user.quote }}”
          </p>

          <div class="flex items-center gap-3">

            <img
              :src="getImageUrl(user.avatar)"
              :alt="'Avatar of ' + user.name"
              class="w-10 h-10 rounded-full object-cover"
            />

            <div>

              <h3
                class="text-sm font-bold leading-none mb-1 transition-colors duration-300"
                :class="
                  isDarkMode
                    ? 'text-white'
                    : 'text-slate-900'
                "
              >
                {{ user.name }}
              </h3>

              <p
                class="text-xs transition-colors duration-300"
                :class="
                  isDarkMode
                    ? 'text-slate-400'
                    : 'text-slate-500'
                "
              >
                {{ user.role }}
              </p>

            </div>
          </div>

        </div>
      </div>
    </div>
  </section>
</template>