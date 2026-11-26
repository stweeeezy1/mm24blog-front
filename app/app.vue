<script setup lang="ts">
const route = useRoute();
</script>

<template>
  <div>
    <el-menu mode="horizontal" :router="true" :default-active="route.path">
      <el-menu-item index="/">Avaleht</el-menu-item>
      <el-menu-item index="/cats">Cats</el-menu-item>
      <el-menu-item index="/kittens">Kittens</el-menu-item>
      <el-menu-item index="/nuustik">Nuustik</el-menu-item>
      <el-menu-item index="/cats/Mustu">Mustu</el-menu-item>
    </el-menu>
    <main style="padding: 1.5rem">
      <NuxtPage />
    </main>
  </div>
</template>
