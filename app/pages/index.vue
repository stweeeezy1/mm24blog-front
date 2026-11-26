<script setup lang="ts">
const posts = ref<any[]>([]);
const total = ref(0);
const perPage = ref(1);
const currentPage = ref(1);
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
  currentPage.value = data.current_page;
  posts.value = data.data.map((post: any) => ({
    title: post.title,
    description: post.snippet,
    image: post.images[0]?.path,
  }));
}

function onPage(page: number) {
  navigateTo({ query: { page } });
  getPosts(page);
}
</script>

<template>
  <div>
    <h1>Avaleht</h1>
    <el-pagination
      :page-size="perPage"
      :total="total"
      :current-page="currentPage"
      layout="prev, pager, next"
      @current-change="onPage"
    />
    <div
      style="display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 1rem"
    >
      <el-card v-for="(p, i) in posts" :key="i">
        <img v-if="p.image" :src="p.image" style="width: 100%" />
        <h3>{{ p.title }}</h3>
        <p>{{ p.description }}</p>
      </el-card>
    </div>
  </div>
</template>
