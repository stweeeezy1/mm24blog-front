<script setup lang="ts">
const items = [
  { label: 'Avaleht', to: '/' },
  { label: 'Cats', to: '/cats' },
  { label: 'Kittens', to: '/kittens' },
  { label: 'Nuustik', to: '/nuustik' },
  { label: 'Mustu', to: '/cats/Mustu' },
];
</script>

<template>
  <UApp>
    <UHeader title="MM24 Blog">
      <UNavigationMenu :items="items" />
    </UHeader>
    <UContainer class="py-6">
      <NuxtPage />
    </UContainer>
  </UApp>
</template>
