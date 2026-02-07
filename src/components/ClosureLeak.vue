<script setup>
// Утечка: объект с замыканием (fn) в window.__leak — глобал держит объект → fn держит data.
import { onMounted, ref } from 'vue'

const id = `closure-${Date.now()}`
const data = ref(new Array(6_553_600).fill(0)) // ~50 MB

onMounted(() => {
  if (!window.__leak) window.__leak = []
  window.__leak.push({
    id,
    fn: () => data.value.length,
  })
})
</script>

<template>
  <div>Closure leak {{ id }} {{ data.length }}</div>
</template>
