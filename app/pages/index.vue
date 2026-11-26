<script setup lang="ts">
const posts = ref<any[]>([]);
const total = ref(0);
const perPage = ref(1);
const first = ref(0);
const route = useRoute();

try {
  await getPosts(Number(route.query.page) || 1);
} catch (e) {
  console.error('API ei vasta', e);
}

async function getPosts(p: number) {
  const data: any = await $fetch('http://localhost:8000/api/posts', {
    query: { page: p },
    headers: { accept: 'application/json' },
  });
  total.value = data.total;
  perPage.value = data.per_page;
  first.value = (data.current_page - 1) * data.per_page;
  posts.value = data.data.map((post: any) => ({
    title: post.title,
    description: post.snippet,
    image: post.images[0]?.path,
  }));
}

function onPage(e: any) {
  navigateTo({ query: { page: e.page + 1 } });
  getPosts(e.page + 1);
}
</script>

<template>
  <div>
    <h1>Avaleht</h1>
    <Paginator :rows="perPage" :totalRecords="total" :first="first" @page="onPage" />
    <div
      style="display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 1rem"
    >
      <Card v-for="(p, i) in posts" :key="i">
        <template #header>
          <img v-if="p.image" :src="p.image" style="width: 100%" />
        </template>
        <template #title>{{ p.title }}</template>
        <template #content>{{ p.description }}</template>
      </Card>
    </div>
  </div>
</template>
