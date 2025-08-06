<script setup lang="ts">

const envfile = import.meta.env.VITE_API_URL
</script>

<template>
  <main>
    <h1>
      {{ envfile }}
    </h1>
  </main>
</template>
