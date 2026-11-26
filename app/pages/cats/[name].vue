<script setup lang="ts">
const route = useRoute();
</script>

<template>
  <h1>Kass: {{ route.params.name }}</h1>
</template>
