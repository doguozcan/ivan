<script setup lang="ts">
import { Head } from '@inertiajs/vue3'

const stack = [
  {
    name: 'Inertia',
    icon: 'i-lucide-layers',
    description:
      'A seamless bridge between Adonis and Vue, enabling SPA experiences with server-side routing.',
  },
  {
    name: 'Vue',
    icon: 'i-lucide-zap',
    description:
      'An approachable, performant, and versatile framework for building reactive user interfaces.',
  },
  {
    name: 'Adonis',
    icon: 'i-lucide-server',
    description:
      'A backend-first, batteries-included, type-safe framework for building robust server-side applications.',
  },
  {
    name: 'Nuxt UI',
    icon: 'i-lucide-paintbrush',
    description:
      'A collection of beautifully designed, accessible, and customizable UI components.',
  },
]
</script>

<template>
  <Head title="Home" />

  <div class="w-full max-w-5xl mx-auto flex flex-col gap-12 py-12">
    <section class="flex flex-col items-center text-center gap-6">
      <UBadge color="neutral" variant="subtle">Starter kit</UBadge>

      <h1 class="text-4xl sm:text-5xl font-bold tracking-tight text-highlighted">
        Build faster with IVAN
      </h1>

      <p class="max-w-xl text-lg text-muted">A modern full-stack starter.</p>
    </section>

    <USeparator />

    <section class="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
      <UCard v-for="item in stack" :key="item.name">
        <div class="flex items-center justify-between">
          <UIcon :name="item.icon" class="size-5 text-muted" />
          <span class="text-2xl font-bold italic text-muted">{{ item.name[0] }}</span>
        </div>

        <h2 class="mt-4 font-semibold text-highlighted">{{ item.name }}</h2>

        <p class="mt-1 text-sm text-muted">{{ item.description }}</p>
      </UCard>
    </section>
  </div>
</template>
