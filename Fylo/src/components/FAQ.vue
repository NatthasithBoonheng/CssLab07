<script setup>
import FAQItem from './FAQItem.vue'

defineProps({
  isDarkMode: Boolean
})

const faqs = [
  {
    question: 'How secure is my data on Fylo?',
    answer:
      'Your data is encrypted both in transit and at rest. We use industry-standard end-to-end encryption protocols alongside multi-factor authentication to ensure maximum security.'
  },
  {
    question: 'Can I access my files offline?',
    answer:
      'Yes, with our desktop and mobile apps, you can mark specific files or entire folders for offline access. Changes will automatically sync once you reconnect.'
  },
  {
    question: 'Is there a limit on file sharing?',
    answer:
      'Free accounts have a generous file-size sharing limit, while premium tier users can share files up to 100GB in size without any download count restrictions.'
  },
  {
    question: 'What happens if I lose my recovery keys?',
    answer:
      'Because we prioritize zero-knowledge encryption, we do not store your recovery keys. We strongly recommend setting up alternative recovery contacts or saving keys securely.'
  }
]
</script>

<template>
  <section
    id="faq"
    class="py-20 transition-colors duration-300 px-6"
    :class="isDarkMode ? 'bg-fylo-dark-bg' : 'bg-slate-50'"
  >
    <div class="max-w-3xl mx-auto">

      <!-- Header -->
      <div class="text-center mb-12">

        <h2
          class="text-2xl md:text-4xl font-bold transition-colors duration-300"
          :class="isDarkMode ? 'text-white' : 'text-slate-900'"
        >
          Frequently Asked Questions
        </h2>

        <p
          class="mt-4 transition-colors duration-300"
          :class="isDarkMode ? 'text-slate-400' : 'text-slate-600'"
        >
          Here are some of our FAQs.
        </p>

      </div>

      <!-- FAQ List -->
      <ul class="space-y-4">
        <FAQItem
          v-for="(faq, index) in faqs"
          :key="index"
          :question="faq.question"
          :answer="faq.answer"
          :index="index"
          :isDarkMode="isDarkMode"
        />
      </ul>

    </div>
  </section>
</template>