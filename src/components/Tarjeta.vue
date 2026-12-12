<script setup>
defineProps({
  nombre: String,
  subtitulo: String,
  mensaje: String,
  enlaces: Array,
})
</script>

<template>
  <section class="caja">
    <h1>{{ nombre }}</h1>
    <h2>{{ subtitulo }}</h2>
    <p>{{ mensaje }}</p>
    <a
      v-for="enlace in enlaces"
      :key="enlace.url"
      class="boton"
      :href="enlace.url"
      target="_blank"
      rel="noopener"
    >
      {{ enlace.texto }}
    </a>
  </section>
</template>