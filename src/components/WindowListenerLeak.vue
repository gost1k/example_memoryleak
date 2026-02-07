<script setup>
// Утечка: window.addEventListener без removeEventListener — window держит обработчик → замыкание держит data.
import { onMounted, ref } from 'vue'

const id = `window-${Date.now()}`
const data = ref(new Array(6_553_600).fill(0)) // ~50 MB

onMounted(() => {
  window.addEventListener('resize', () => void data.value.length)
})
</script>

<template>
  <div>Window leak {{ id }} {{ data.length }}</div>
</template>
