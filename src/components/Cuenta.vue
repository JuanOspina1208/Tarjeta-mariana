<script setup>
import { ref, computed, onUnmounted } from 'vue'
const props = defineProps({ fecha: String })

const ahora = ref(Date.now())
const id = setInterval(() => (ahora.value = Date.now()), 1000)
onUnmounted(() => clearInterval(id))

const partes = computed(() => {
  const s = Math.max(0, Math.floor((new Date(props.fecha) - ahora.value) / 1000))
  return {
    Días: Math.floor(s / 86400),
    Horas: Math.floor(s / 3600) % 24,
    Minutos: Math.floor(s / 60) % 60,
    Segundos: s % 60,
  }
})
</script>

<template>
  <h2>Faltan:</h2>
  <div class="cuenta">
    <div v-for="(valor, nombre) in partes" :key="nombre">
      <h2>{{ valor }}</h2>
      <small>{{ nombre }}</small>
    </div>
  </div>
</template>

<style scoped>
.cuenta { display: flex; gap: 16px; }
</style>