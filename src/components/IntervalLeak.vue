<script setup>
// Утечка: setInterval без clearInterval в onUnmounted — таймер держит замыкание → data не освобождается.
import { onMounted, ref } from 'vue'

const id = `interval-${Date.now()}`
const data = ref(new Array(6_553_600).fill(0)) // ~50 MB

onMounted(() => {
  setInterval(() => void data.value.length, 1000)
})
</script>

<template>
  <div>Interval leak {{ id }} {{ data.length }}</div>
</template>
