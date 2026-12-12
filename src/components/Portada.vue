<script setup>
defineProps({ titulo: String, boton: String })
defineEmits(['abrir'])
</script>

<template>
  <section class="caja">
    <h1>{{ titulo }}</h1>
    <button class="boton" @click="$emit('abrir')">{{ boton }}</button>
  </section>
</template>