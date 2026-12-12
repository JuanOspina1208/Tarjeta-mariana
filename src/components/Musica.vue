<script setup>
import { ref } from 'vue'
defineProps({ src: String })
const audio = ref(null)
const sonando = ref(false)
const alternar = () => (audio.value.paused ? audio.value.play() : audio.value.pause())
</script>

<template>
  <button class="boton" @click="alternar">{{ sonando ? '⏸ Pausar' : '♫ Escuchar' }}</button>
  <audio ref="audio" :src="src" loop @play="sonando = true" @pause="sonando = false"></audio>
  <p>La música hace parte de esta experiencia</p>
</template>