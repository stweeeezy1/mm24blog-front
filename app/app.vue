<script setup lang="ts">
const items = [
  { label: 'Avaleht', route: '/' },
  { label: 'Cats', route: '/cats' },
  { label: 'Kittens', route: '/kittens' },
  { label: 'Nuustik', route: '/nuustik' },
  { label: 'Mustu', route: '/cats/Mustu' },
];
</script>

<template>
  <div>
    <Menubar :model="items">
      <template #item="{ item }">
        <NuxtLink :to="item.route" class="p-menubar-item-link" style="padding: 0.75rem 1rem">
          {{ item.label }}
        </NuxtLink>
      </template>
    </Menubar>
    <main style="padding: 1.5rem">
      <NuxtPage />
    </main>
  </div>
</template>
