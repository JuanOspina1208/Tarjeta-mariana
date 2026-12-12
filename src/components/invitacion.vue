<script setup>
import { c } from '../data/contenido'
const ocultar = (e) => (e.target.style.display = 'none')
</script>

<template>
  <section class="inv">
    <img class="flor arriba" :src="c.floresArriba" alt="" @error="ocultar" />
    <div class="esquina"></div>
    <img class="silueta" :src="c.silueta" alt="" @error="ocultar" />
    <h1>{{ c.titulo }}</h1>
    <h3 class="lineas">{{ c.subtitulo }}</h3>
    <p><em>{{ c.saludo }}</em></p>
    <p>{{ c.anuncio }}</p>

    <div class="ovalo">
      <h1 class="nombre">{{ c.nombre }}</h1>
      <h3>{{ c.apellidos }}</h3>
      <h3>{{ c.evento }}</h3>
    </div>

    <p>{{ c.historia }}</p>
    <h3>{{ c.dia }}<br />{{ c.fechaTexto }}</h3>

    <a class="tarjeta" :href="c.recepcion.mapa" target="_blank" rel="noopener">
      <span>🥂</span>
      <div>
        <h3>Recepción — {{ c.recepcion.hora }}</h3>
        <p>{{ c.recepcion.sitio }}</p>
      </div>
    </a>
    <div class="tarjeta"><div>
        <h3>Código de vestimenta</h3>
        <p>{{ c.vestimenta }}</p>
      </div>
    </div>

    <a class="boton" :href="c.confirmar" target="_blank" rel="noopener">Confirmar asistencia</a>
    <h1>{{ c.despedida }}</h1>
    <img class="flor abajo" :src="c.floresAbajo" alt="" @error="ocultar" />
  </section>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Crimson+Text:ital@0;1&display=swap');

.inv { gap: 16px; padding: 48px 24px 90px; font-family: 'Crimson Text', serif; font-style: normal; }
p { max-width: none; font-size: 1rem; line-height: 1.4; }
h1 { font-size: 2.7rem; }
h3 { font-family: 'Crimson Text', serif; font-size: 1.15rem; letter-spacing: 1px; }
.silueta { width: 130px; }
.lineas { width: 100%; font-size: 1.4rem; padding: 4px; }
.ovalo {
  width: 100%; padding: 32px 16px; color: #5a2e35; border-radius: 50%;
  border: 3px double var(--dorado);
}
.nombre { font-size: 4rem; }
.tarjeta {
  width: 100%; display: flex; align-items: center; gap: 12px; padding: 12px;
  border: 3px double var(--dorado); color: inherit; text-decoration: none;
}
.tarjeta span { font-size: 1.8rem; }
.tarjeta div { flex: 1; }
.tarjeta p { white-space: pre-line; }
.esquina {
  position: absolute !important; top: 16px; right: 16px; width: 110px; height: 150px;
  border-top: 2px solid var(--dorado); border-right: 2px solid var(--dorado);
}
.arriba { top: 0; left: -30px; width: 160px; }
.abajo { top: auto; bottom: 0; right: -30px; width: 160px; }
</style>