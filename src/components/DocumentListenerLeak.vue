<script setup>
// Утечка: document.addEventListener без removeEventListener — document держит обработчик → замыкание держит data.
import { onMounted, ref } from 'vue'

const id = `doc-${Date.now()}`
const data = ref(new Array(6_553_600).fill(0)) // ~50 MB

onMounted(() => {
  document.addEventListener('keydown', () => void data.value.length)
})
</script>

<template>
  <div>Doc leak {{ id }} {{ data.length }}</div>
</template>
