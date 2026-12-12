<script setup>
import { ref } from 'vue'
defineProps({ src: String })
const falla = ref(false)
</script>

<template>
  <div class="foto">
    <span v-if="falla">Agrega: {{ src }}</span>
    <img v-else :src="src" alt="Foto" @error="falla = true" />
  </div>
</template>

<style scoped>
.foto { width: 100%; aspect-ratio: 2 / 3; border: 2px solid var(--dorado); padding: 4px; display: grid; overflow: hidden; }
img { width: 100%; height: 100%; min-height: 0; object-fit: cover; }
span { place-self: center; font-size: .8rem; overflow-wrap: anywhere; }
</style>