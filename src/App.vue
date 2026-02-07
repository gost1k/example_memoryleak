<script setup>
import { ref } from 'vue'
import CleanComponent from './components/CleanComponent.vue'
import DocumentListenerLeak from './components/DocumentListenerLeak.vue'
import IntervalLeak from './components/IntervalLeak.vue'
import WindowListenerLeak from './components/WindowListenerLeak.vue'
import ClosureLeak from './components/ClosureLeak.vue'

const showClean = ref(false)
const showDocumentLeak = ref(false)
const showIntervalLeak = ref(false)
const showWindowLeak = ref(false)
const showClosureLeak = ref(false)
</script>

<template>
  <div class="app">
    <h1>Утечки памяти — демо</h1>
    <p>Включай/выключай компоненты по кнопкам. Делай Heap snapshot до и после размонтирования — утечки видны по удерживаемым объектам.</p>

    <div class="controls">
      <button type="button" @click="showClean = !showClean">
        {{ showClean ? 'Снять' : 'Монтировать' }} — Без утечки
      </button>
      <button type="button" @click="showDocumentLeak = !showDocumentLeak">
        {{ showDocumentLeak ? 'Снять' : 'Монтировать' }} — document.addEventListener
      </button>
      <button type="button" @click="showIntervalLeak = !showIntervalLeak">
        {{ showIntervalLeak ? 'Снять' : 'Монтировать' }} — setInterval
      </button>
      <button type="button" @click="showWindowLeak = !showWindowLeak">
        {{ showWindowLeak ? 'Снять' : 'Монтировать' }} — window.addEventListener
      </button>
      <button type="button" @click="showClosureLeak = !showClosureLeak">
        {{ showClosureLeak ? 'Снять' : 'Монтировать' }} — замыкание + глобал
      </button>
    </div>

    <div class="panels">
      <CleanComponent v-if="showClean" />
      <DocumentListenerLeak v-if="showDocumentLeak" />
      <IntervalLeak v-if="showIntervalLeak" />
      <WindowListenerLeak v-if="showWindowLeak" />
      <ClosureLeak v-if="showClosureLeak" />
    </div>
  </div>
</template>

<style scoped>
.app {
  font-family: system-ui, sans-serif;
  padding: 1rem;
  max-width: 640px;
  margin: 0 auto;
}

h1 {
  font-size: 1.25rem;
  margin-bottom: 0.5rem;
}

p {
  color: #555;
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.controls button {
  padding: 0.5rem 0.75rem;
  cursor: pointer;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: #f5f5f5;
}

.controls button:hover {
  background: #eee;
}

.panels {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
</style>
