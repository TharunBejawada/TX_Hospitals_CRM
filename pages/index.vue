<template>
  <div class="space-y-4">
    <h1 class="text-2xl font-semibold">TX Hospitals CRM Dashboard</h1>

  </div>
</template>

<script setup lang="ts">
const api = useApi()



async function load() {
  try {
    const { data } = await api.get('') 
  } catch (e: any) {
    console.error(e)
  } finally {
  }
}

onMounted(load)
</script>
