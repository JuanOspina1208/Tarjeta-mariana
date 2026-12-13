<script setup>
import { c } from './data/contenido'
import Foto from './components/Foto.vue'
import Cuenta from './components/Cuenta.vue'
import Musica from './components/Musica.vue'
import Inicio from './components/Inicio.vue'

const tema = Object.fromEntries(
  Object.entries(c.colores).map(([k, v]) => [`--${k}`, v]),
)
const ocultar = (e) => (e.target.style.display = 'none')
</script>

<template>
  <main :style="tema">

    <img :src="c.inicio.portada" alt="Portada" style="display: block; width: 30%; margin: 24px auto 0" @error="ocultar" />

    <Inicio />

    <section>
      <Foto v-if="c.carta.imagen" :src="c.carta.imagen" />
      <img class="flor izq" :src="c.inicio.imagen" alt="" @error="ocultar" />
      <img class="silueta" :src="c.silueta" alt="" @error="ocultar" />
      <h1>{{ c.carta.titulo }}</h1>
      <h3 class="lineas">{{ c.carta.subtitulo }}</h3>
      <p>{{ c.carta.texto }}</p>
      <img class="abeja-separador" src="/img/abeja transparente.png" alt="" @error="ocultar" />
    </section>

    <section>
      <Musica :src="c.musica" />
      <h2>{{ c.evento }}</h2>
      <p>{{ c.historia }}</p>
      <img class="abeja-separador" src="/img/abeja transparente.png" alt="" @error="ocultar" />
    </section>

    <section>
      <div class="marco">
        <img
          src="/img/Recuadro.jpeg"
          alt="Fotos de Mariana"
          style="display: block; width: 100%; height: auto"
        />
      </div>
      <p>{{ c.frase }}</p>
      <img class="abeja-separador" src="/img/abeja transparente.png" alt="" @error="ocultar" />
    </section>

    <section>
      <img class="flor der" :src="c.flores" alt="" @error="ocultar" />
      <h2>{{ c.evento }}</h2>
      <h3>{{ c.dia }}</h3>
      <h2 class="lineas">{{ c.fechaTexto }}</h2>
      <article v-for="l in c.lugares" :key="l.titulo">
        <span class="icono">{{ l.icono }}</span>
        <img class="icono-vestimenta" src="/img/copas.png" alt="">
        <h2>{{ l.titulo }}</h2>
        <h3>{{ l.hora }}</h3>
        <p>{{ l.sitio }}</p>
        <a class="boton" :href="l.mapa" target="_blank" rel="noopener">Ver ubicación</a>
      </article>
      <Cuenta :fecha="c.fecha" />
      <img class="abeja-separador" src="/img/abeja transparente.png" alt="" @error="ocultar" />
    </section>

    <section>
      <div class="marco">
        <img class="icono-vestimenta" src="/img/iconos_transparente.png" alt="Código de vestimenta" />
        <h1 class="rosa">Código de vestimenta</h1>
        <p>{{ c.vestimenta }}</p>
      </div>
      <img class="abeja-separador" src="/img/abeja transparente.png" alt="" @error="ocultar" />
    </section>

    <section>
      <Foto src="/img/celsio-1.jpeg" />
      <img class="icono-vestimenta" src="/img/imagenInvitacion.png" alt="Lluvia de sobres" />
      <p>{{ c.regalo }}</p>
      <h1 class="rosa">{{ c.regaloTipo }}</h1>
      <div class="par">
        <Foto v-for="f in c.fotos.par2" :key="f" :src="f" />
      </div>
      <img class="abeja-separador" src="/img/abeja transparente.png" alt="" @error="ocultar" />
    </section>

    <section>
      <img class="flor izq" :src="c.flores" alt="" @error="ocultar" />
      <Foto class="foto-final" :src="c.fotos.final" />
      <p>{{ c.confirmar.texto }}</p>
      <a class="boton" :href="c.confirmar.url" target="_blank" rel="noopener">Confirmar asistencia</a>
      <h1 class="rosa">{{ c.despedida }}</h1>
    </section>
  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Alegreya:ital@1&family=Cinzel&family=Pinyon+Script&display=swap');

- { box-sizing: border-box; margin: 0; }
body { background: #e9dfda; }
main {
  max-width: 430px; margin: auto; overflow: hidden;
  background: radial-gradient(#b3966818 1px, transparent 1px) 0 0 / 7px 7px, var(--fondo);
  color: var(--texto); box-shadow: 0 0 40px #0002;
  font: italic 1.1rem/1.6 Alegreya, serif; text-align: center;
}
section { position: relative; display: grid; grid-template-columns: minmax(0, 1fr); justify-items: center; gap: 20px; padding: 60px 30px; }
section:not(:last-child)::after { content: '— ❦ —'; color: var(--dorado); margin-top: 16px; }
section > :not(.flor) { position: relative; z-index: 1; }

.abeja {
  position: absolute;
  top: 42px;
  right: 28px;
  width: 68px;
  height: auto;
  pointer-events: none;
  z-index: 2;
}

.abeja-separador {
  display: block;
  width: 42px;
  height: auto;
  margin-top: -10px;
  pointer-events: none;
}

h1 { font: 3.4rem/1.15 'Pinyon Script', cursive; }
h2, h3 { font-family: Cinzel, serif; font-style: normal; font-weight: 400; text-transform: uppercase; letter-spacing: 4px; }
h2 { color: var(--rosa); font-size: 1.8rem; }
h3 { font-size: 1.1rem; }
p { white-space: pre-line; max-width: 32ch; }
.rosa { color: var(--rosa); }
.lineas { border-block: 1px solid var(--dorado); padding: 10px 18px ; }
.silueta { width: 160px; aspect-ratio: 1; object-fit: cover; border: 4px double var(--texto); border-radius: 50%; }

.icono { font-size: 3rem; }

.boton {
  padding: 14px 30px; border: 0; border-radius: 16px; background: var(--rosa); color: #fff;
  font: 0.95rem Cinzel, serif; letter-spacing: 1px; text-decoration: none; cursor: pointer;
  box-shadow: 0 8px 18px #c8929c66; transition: transform .2s;
}
.boton:hover { transform: translateY(-3px); }

main .foto.foto { background: #ffffff; padding: 6px; border-width: 1px; box-shadow: 0 10px 24px #0002; outline: 1px solid var(--dorado); outline-offset: 7px; }
section > .foto { max-width: 280px; }
section > .foto.foto-final { max-width: 100%; width: 100%; }

.par { display: flex; gap: 10px; width: calc(100% + 24px); margin-inline: -12px; padding: 12px 0; }
.par > * { flex: 1; min-width: 0; }
.par img, .par .foto { width: 100%; }
.inclinadas > :first-child { rotate: -7deg; }
.inclinadas > :last-child { rotate: 7deg; }

main .cuenta.cuenta { gap: 8px; }
.cuenta > div { min-width: 76px; padding: 10px 4px; background: #fff; border: 1px solid var(--dorado); border-radius: 40px 40px 8px 8px; }
.cuenta h2 { font-size: 1.5rem; letter-spacing: 0; color: var(--dorado); }

.flor { position: absolute; top: 0; width: 150px; pointer-events: none; }
.izq { left: -30px; }
.der { right: -30px; scale: -1 1; }

@supports (animation-timeline: view()) {
  section > :not(.flor, .par) { animation: aparecer linear both; animation-timeline: view(); animation-range: entry 0% entry 60%; }
}
@keyframes aparecer { from { opacity: 0; translate: 0 30px; } }

/* Acabado visual */
body {
  min-height: 100vh;
  background: radial-gradient(circle at 50% 20%, #7a4750, #f5f3f7 75%) fixed;
}
main {
  margin: 24px auto;
  border-radius: 18px;
  background: var(--fondo) url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8' numOctaves='3'/%3E%3CfeColorMatrix values='0 0 0 0 .5 0 0 0 0 .4 0 0 0 0 .3 0 0 0 .12 0'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  box-shadow: 0 0 0 1px var(--dorado), 0 0 0 7px var(--fondo), 0 0 0 8px var(--dorado), 0 30px 60px #0007;
}
.boton {
  background: linear-gradient(135deg, #8a4a55, #5a2e35);
  border: 1px solid var(--dorado);
  border-radius: 999px;
  box-shadow: 0 8px 20px #5a2e3540;
}
.icono-vestimenta {
  display: block;
  margin: 1rem auto;
  width: 140px;
  max-width: 80%;
  height: auto;
}
@media (max-width: 460px) {
  main { margin: 12px; }
}
/* Marco antiguo dorado: recuadros */
main .marco, main article {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
  width: 100%;
  margin: 22px 0;
  padding: 40px 18px;
  border: 48px solid transparent;
  border-image: url('/img/marcoNuevo.png') 80 / 48px stretch;
  border-radius: 0;
  outline: 0;
  background: transparent;
  box-shadow: none;
  text-align: center;
}
main .marco > *, main article > * { margin: 0; max-width: 100%; }
main article .icono:empty { display: none; }
main .marco .icono-vestimenta, main article .icono-vestimenta { width: 110px; }
main article .boton { margin-top: 12px; }

/* Marco antiguo dorado: fotos */
main .foto.foto {
  border: 30px solid transparent;
  border-image: url('/img/marcoNuevo.png') 80 / 30px stretch;
  padding: 0;
  background: transparent;
  outline: 0;
  box-shadow: none;
}
main .par .foto.foto { border-width: 20px; border-image-width: 20px; }
main .par { gap: 14px; padding-inline: 0; }
/* Marco floral con ramos en las esquinas */
main {
  position: relative;
  padding-block: 60px;
  border: 22px solid transparent;
  border-image: url('/img/enredadera.png') 60 / 22px round;
  border-radius: 0;
  box-shadow: 0 30px 60px #0007;
}
main::before, main::after {
  content: '';
  position: absolute;
  z-index: 2;
  width: 240px;
  height: 240px;
  background: url('/img/esquinaRosas.png') center / contain no-repeat;
  pointer-events: none;
}
main::before { top: 0; left: 0; }
main::after { bottom: 0; right: 0; rotate: 180deg; }

main section { padding-inline: 18px; }
main .cuenta { width: 100%; }
main .cuenta > div { min-width: 0; flex: 1; }

@media (max-width: 460px) {
  main { margin: 6px; border-width: 18px; border-image-width: 18px; }
  main::before, main::after { width: 180px; height: 180px; }
}
</style>