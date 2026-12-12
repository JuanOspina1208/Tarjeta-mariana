<script setup>
import { c } from '../data/contenido'

const i = c.inicio
const medidas = Object.fromEntries(
  Object.entries(i.ajustes).map(([k, v]) => [`--t-${k}`, v]),
)
const ocultar = (e) => (e.target.style.display = 'none')
</script>

<template>
  <div class="inicio" :style="medidas">
    <img class="perfil" :src="c.silueta" alt="" @error="ocultar" />

    <h1 class="titulo">{{ i.titulo }}</h1>
    <h2 class="subtitulo">{{ i.subtitulo }}</h2>

    <div class="carta">
      <p>{{ i.saludo }}</p>
      <p>{{ i.anuncio }}</p>
      <p>{{ i.historia }}</p>
      <p>{{ i.cierre }}</p>
    </div>

    <h2 class="nombre">{{ i.nombre }}</h2>
    <p class="apellidos">{{ i.apellidos }} · {{ i.evento }}</p>

    <a class="boton" :href="c.confirmar.url" target="_blank" rel="noopener">{{ i.boton }}</a>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@500&family=Fondamento&family=Pinyon+Script&display=swap');

.inicio {
  display: flex; flex-direction: column; align-items: center;
  gap: var(--t-espacio); padding: 40px 36px; color: #1d1715; font-style: normal;
}
.perfil { width: var(--t-silueta); aspect-ratio: 1; object-fit: cover; border-radius: 50%; }
.titulo { font: var(--t-titulo)/1.2 'Pinyon Script', cursive; }
.subtitulo {
  width: 100%; padding: 8px 0; border-block: 1px solid #8a827a; color: inherit;
  font: 500 var(--t-subtitulo) 'Cormorant Garamond', serif;
  letter-spacing: 6px; text-transform: uppercase;
}
.carta { display: grid; gap: 22px; width: 100%; text-align: justify; }
p { max-width: none; font: var(--t-texto)/1.55 'Fondamento', cursive; }
.nombre {
  margin-top: 16px; color: #5a2e35; text-transform: none; letter-spacing: 0;
  font: var(--t-nombre)/1.1 'Pinyon Script', cursive;
}
.apellidos { letter-spacing: 2px; text-transform: uppercase; }
</style>