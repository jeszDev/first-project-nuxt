<script setup lang="ts">
import type { NuxtError } from '#app'

const props = defineProps<{
  error: NuxtError
}>()
</script>

<template>
  <!-- <UApp>
    <UHeader /> -->

    <UError
      :error="error" 
      :clear="{
        size: 'XL',
        icon: 'i-lucide-arrow-left',
        class: 'rounded-full px-4 py-2',
      }"
      :ui="{
        statusCode: 'text-9xl font-thin'
      }"
    />

    <!-- <UFooter />
  </UApp> -->
</template>
