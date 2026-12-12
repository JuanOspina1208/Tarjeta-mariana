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
    <img class="ramo" :src="c.flores" alt="" @error="ocultar" />
    <span class="esquina"></span>
    <img class="perfil" :src="c.silueta" alt="" @error="ocultar" />

    <h1 class="titulo">{{ i.titulo }}</h1>
    <h3 class="subtitulo">{{ i.subtitulo }}</h3>
    <p><em>{{ i.saludo }}</em></p>
    <p>{{ i.anuncio }}</p>

    <div class="ovalo">
      <h1 class="nombre">{{ i.nombre }}</h1>
      <h3>{{ i.apellidos }}</h3>
      <h3>{{ i.evento }}</h3>
    </div>

    <p>{{ i.historia }}</p>
    <a class="boton" :href="c.confirmar.url" target="_blank" rel="noopener">{{ i.boton }}</a>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Crimson+Text:ital@0;1&display=swap');

.inicio {
  position: relative; display: flex; flex-direction: column; align-items: center;
  gap: var(--t-espacio); padding: 48px 24px; font-family: 'Crimson Text', serif; font-style: normal;
}
.inicio > :not(.ramo, .esquina) { position: relative; z-index: 1; }
p { max-width: none; font-size: var(--t-texto); line-height: 1.4; }
h3 { font-family: 'Crimson Text', serif; font-size: 1.15rem; letter-spacing: 1px; }
.titulo { font-size: var(--t-titulo); }
.subtitulo { width: 90%; padding: 4px; border-block: 1px solid var(--dorado); font-size: var(--t-subtitulo); }
.perfil { width: var(--t-silueta); aspect-ratio: 1; object-fit: cover; border: 4px double var(--texto); border-radius: 50%; }
.ovalo { width: 100%; padding: 32px 16px; border: 3px double var(--dorado); border-radius: 50%; color: #5a2e35; }
.nombre { font-size: var(--t-nombre); }
.ramo { position: absolute; top: 0; left: -30px; width: var(--t-flores); }
.esquina { position: absolute; top: 16px; right: 16px; width: 100px; height: 140px; border-top: 2px solid var(--dorado); border-right: 2px solid var(--dorado); }
</style>