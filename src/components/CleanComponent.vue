<script setup>
// Без утечки: в onUnmounted снимаем listener — ссылка с document пропадает, data освобождается.
import { onMounted, onUnmounted, ref } from 'vue'

const id = `clean-${Date.now()}`
const data = ref(new Array(6_553_600).fill(0)) // ~50 MB

const onClick = () => {}

onMounted(() => {
  document.addEventListener('click', onClick)
})

onUnmounted(() => {
  document.removeEventListener('click', onClick)
})
</script>

<template>
  <div>Clean {{ id }} {{ data.length }}</div>
</template>
