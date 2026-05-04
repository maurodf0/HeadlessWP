<script setup lang="ts">
const { load } = useScript({
  src: 'https://cloud.umami.is/script.js',
  defer: true,
  'data-website-id': '6239dbb7-af6a-4329-9f10-f0be126d5e8a'
})

// opzionale: carica subito
load()
</script>

<template>
      <NuxtLayout>
        <NuxtPage />
      </NuxtLayout>
</template>

