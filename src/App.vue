<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

interface CountdownState {
  days: string
  hours: string
  minutes: string
  seconds: string
  isNewYear: boolean
}

interface Snowflake {
  id: number
  left: string
  size: string
  duration: string
  delay: string
  opacity: number
}

interface FloatingItem {
  id: number
  x: number
  y: number
  emoji: string
}

type Stage = 'cat' | 'envelope' | 'letter'

const cartaParrafos: string[] = [
  'Se acaba el año y, aunque entre España y Venezuela haya un océano y unas cuantas horas de diferencia, quería que supieras que has sido una de las partes más bonitas, especial e importante de este 2026.',
  'Todo este año traté de estar lo más presente posible para ti a pesar de la distancia, de verdad espero que te hayas sentido querida y acompañada en cada momento.',
  'Si pudiera mandarte un gatico real a cruzar el Atlántico con esta carta, lo haría. Mientras tanto, te hice este pequeño rincón con mucho cariño.',
  'Te deseo un año nuevo lleno de calma, de metas cumplidas, de muchos más conciertos y de muchísimas razones para sonreír. Ojalá el próximo nos toque celebrar más cerca.',
  'Feliz Año Nuevo, Cris. Gracias por existir y ser la mujer más preciosa de mi vida. Tienes una casita en mi corazón 🩵'
]

const VENEZUELA_TZ = 'America/Caracas'
const TARGET_YEAR = 2027

const countdown = ref<CountdownState>({
  days: '00',
  hours: '00',
  minutes: '00',
  seconds: '00',
  isNewYear: false
})

const getZonedTargetMs = (): number => {
  const baseUtc = Date.UTC(TARGET_YEAR, 0, 1, 0, 0, 0)
  const parts = new Intl.DateTimeFormat('en-CA', {
    timeZone: VENEZUELA_TZ,
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit',
    hour12: false
  }).formatToParts(new Date(baseUtc))

  const map: Record<string, string> = {}
  for (const part of parts) {
    map[part.type] = part.value
  }

  const zonedAsUtc = Date.UTC(
    Number(map.year),
    Number(map.month) - 1,
    Number(map.day),
    Number(map.hour),
    Number(map.minute),
    Number(map.second)
  )
  const offsetMs = zonedAsUtc - baseUtc
  return baseUtc - offsetMs
}

const targetMs = getZonedTargetMs()
let timerId: ReturnType<typeof setInterval> | null = null

const pad = (n: number): string => String(Math.max(0, n)).padStart(2, '0')

const updateCountdown = (): void => {
  const diff = targetMs - Date.now()
  if (diff <= 0) {
    countdown.value = {
      days: '00',
      hours: '00',
      minutes: '00',
      seconds: '00',
      isNewYear: true
    }
    return
  }

  const totalSec = Math.floor(diff / 1000)
  countdown.value = {
    days: pad(Math.floor(totalSec / 86400)),
    hours: pad(Math.floor((totalSec % 86400) / 3600)),
    minutes: pad(Math.floor((totalSec % 3600) / 60)),
    seconds: pad(totalSec % 60),
    isNewYear: false
  }
}

const snowflakes: Snowflake[] = Array.from({ length: 28 }, (_, i: number) => ({
  id: i,
  left: `${(i * 37) % 100}%`,
  size: `${6 + (i % 4) * 2.5}px`,
  duration: `${8 + (i % 6) * 2}s`,
  delay: `${-(i % 7) * 1.4}s`,
  opacity: 0.35 + (i % 5) * 0.12
}))

onMounted(() => {
  updateCountdown()
  timerId = window.setInterval(updateCountdown, 1000)
})

onUnmounted(() => {
  if (timerId !== null) window.clearInterval(timerId)
})

// --- ESTADO ---
// 'cat' | 'envelope' | 'letter'
const stage = ref<Stage>('cat')
const envelopeOpen = ref<boolean>(false)
const floatingItems = ref<FloatingItem[]>([])

const spawnParticle = (x: number, y: number, emojis: string[]): void => {
  const id = Date.now() + Math.random()
  const emoji = emojis[Math.floor(Math.random() * emojis.length)] ?? '✨'
  floatingItems.value.push({ id, x, y, emoji })
  window.setTimeout(() => {
    floatingItems.value = floatingItems.value.filter((item) => item.id !== id)
  }, 1200)
}

const goToEnvelope = (e: MouseEvent): void => {
  spawnParticle(e.clientX, e.clientY, ['🐾', '🎄', '✨'])
  stage.value = 'envelope'
}

const openEnvelope = (): void => {
  if (envelopeOpen.value) return
  envelopeOpen.value = true

  for (let i = 0; i < 18; i++) {
    window.setTimeout(() => {
      const x = window.innerWidth * (0.2 + Math.random() * 0.6)
      const y = window.innerHeight * (0.3 + Math.random() * 0.4)
      spawnParticle(x, y, ['✨', '🎆', '🐾', '💛', '🤍'])
    }, i * 60)
  }

  window.setTimeout(() => {
    stage.value = 'letter'
  }, 1100)
}

const reset = (): void => {
  stage.value = 'cat'
  envelopeOpen.value = false
}
</script>

<template>
  <main class="scene">
    <div class="snow-layer" aria-hidden="true">
      <span
        v-for="flake in snowflakes"
        :key="flake.id"
        class="snowflake"
        :style="{
          left: flake.left,
          width: flake.size,
          height: flake.size,
          animationDuration: flake.duration,
          animationDelay: flake.delay,
          opacity: flake.opacity
        }"
      />
    </div>

    <!-- Partículas flotantes -->
    <div
      v-for="p in floatingItems"
      :key="p.id"
      class="particle"
      :style="{ left: `${p.x}px`, top: `${p.y}px` }"
    >
      {{ p.emoji }}
    </div>

    <!-- Barra superior: contador Venezuela -->
    <header class="top-bar">
      <div class="countdown-badge" aria-live="polite">
        <template v-if="countdown.isNewYear">
          <span>¡Feliz 2027 en Venezuela! 🎉</span>
        </template>
        <template v-else>
          <span class="cd-label">Faltan para 2027 (VE):</span>
          <span class="cd-time">
            {{ countdown.days }}d · {{ countdown.hours }}h · {{ countdown.minutes }}m · {{ countdown.seconds }}s
          </span>
        </template>
      </div>
    </header>

    <Transition name="fade-scale" mode="out-in">
      <section v-if="stage === 'cat'" key="cat" class="card-center">
        <div class="speech-bubble">
          <p>
            Cris, te traigo esta cartita desde España porque César quiere
            recordarte lo especial que fuiste para él este año.
          </p>
        </div>

        <div class="gif-frame">
          <img
            src="/gato.gif"
            alt="Gatico pixel art saltando"
            class="cat-gif"
          />
        </div>

        <button class="primary-btn" @click="goToEnvelope">
          Abrir carta 💌
        </button>
      </section>

      <!-- PASO 2: EL SOBRE SELLADO -->
      <section v-else-if="stage === 'envelope'" key="envelope" class="card-center">
        <p class="subtitle">Para ti, con mucho cariño</p>

        <div
          class="envelope"
          :class="{ open: envelopeOpen }"
          @click="openEnvelope"
          role="button"
          tabindex="0"
        >
          <div class="envelope-flap"></div>
          <div class="envelope-letter-preview">Para Cris</div>
          <div class="envelope-body"></div>
          <div class="wax-seal">🐾</div>
        </div>
      </section>

      <!-- PASO 3: LA CARTA -->
      <article v-else-if="stage === 'letter'" key="letter" class="letter-paper">
        <div class="letter-header">
          <img src="/gato.gif" alt="Gatico" class="mini-cat" />
          <h1>Feliz Año Nuevo</h1>
          <p class="letter-date">31 de diciembre de 2026</p>
        </div>

        <div class="letter-body">
          <p
            v-for="(p, i) in cartaParrafos"
            :key="i"
            class="paragraph"
            :style="{ animationDelay: `${i * 0.22}s` }"
          >
            {{ p }}
          </p>
        </div>

        <div class="letter-footer">
          <p>Con mucho cariño,</p>
          <strong>César</strong>
          <div class="actions">
            <button class="replay-btn" @click="reset">Volver a ver 🐾</button>
          </div>
        </div>
      </article>
    </Transition>
  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Caveat:wght@500;700&family=Quicksand:wght@500;600;700&display=swap');

:global(body) {
  margin: 0;
  font-family: 'Quicksand', sans-serif;
  background: #142622;
  color: #fff8f0;
  overflow-x: hidden;
}

.scene {
  min-height: 100svh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 6.4rem 1.5rem 2.2rem;
  position: relative;
  background:
    radial-gradient(circle at 50% 10%, rgba(255, 209, 102, 0.16), transparent 45%),
    radial-gradient(circle at 20% 85%, rgba(164, 42, 62, 0.22), transparent 50%),
    linear-gradient(180deg, #162b26 0%, #241923 65%, #151018 100%);
  box-sizing: border-box;
}

/* NIEVE */
.snow-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 1;
}

.snowflake {
  position: absolute;
  top: -16px;
  border-radius: 50%;
  background: #fffaf2;
  box-shadow: 0 0 6px rgba(255, 250, 242, 0.7);
  animation: snowfall linear infinite;
}

@keyframes snowfall {
  0% { transform: translate3d(0, -16px, 0); }
  50% { transform: translate3d(14px, 50vh, 0); }
  100% { transform: translate3d(-10px, 105vh, 0); }
}

.top-bar {
  position: fixed;
  top: 1.45rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.5rem;
  z-index: 10;
  width: calc(100% - 2rem);
  max-width: 680px;
}

.countdown-badge {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.82rem;
  font-weight: 600;
  padding: 0.4rem 0.9rem;
  border-radius: 999px;
  background: rgba(186, 56, 76, 0.28);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 214, 130, 0.35);
  color: #fff0d6;
}

.cd-time {
  font-variant-numeric: tabular-nums;
  font-weight: 700;
}

.card-center {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 1.25rem;
  max-width: 360px;
  width: 100%;
  z-index: 2;
}

/* GLOBO DE TEXTO */
.speech-bubble {
  position: relative;
  background: #fff7ec;
  color: #4a3728;
  padding: 1rem 1.2rem;
  border-radius: 18px;
  border: 3px solid #d4ab79;
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.32);
  font-weight: 600;
  line-height: 1.45;
  font-size: 0.98rem;
}

.speech-bubble p {
  margin: 0;
}

.speech-bubble::after {
  content: '';
  position: absolute;
  bottom: -12px;
  left: 50%;
  transform: translateX(-50%);
  border-width: 12px 10px 0;
  border-style: solid;
  border-color: #d4ab79 transparent transparent;
}

/* MARCO DEL GIF */
.gif-frame {
  width: 220px;
  height: 220px;
  border-radius: 20px;
  overflow: hidden;
  border: 4px solid #e6c69c;
  box-shadow: 0 16px 38px rgba(0, 0, 0, 0.48);
  background: #d4ab79;
}

.cat-gif {
  width: 100%;
  height: 100%;
  object-fit: cover;
  image-rendering: pixelated;
  display: block;
}

.primary-btn {
  font-family: 'Quicksand', sans-serif;
  font-size: 1rem;
  font-weight: 700;
  padding: 0.85rem 1.8rem;
  border-radius: 999px;
  border: none;
  background: linear-gradient(135deg, #e8b87d, #c85a6e);
  color: #fffaf2;
  cursor: pointer;
  box-shadow: 0 8px 22px rgba(200, 90, 110, 0.35);
  transition: transform 0.15s ease, box-shadow 0.2s ease;
}

.primary-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 26px rgba(232, 184, 125, 0.4);
}

.primary-btn:active {
  transform: scale(0.96);
}

.subtitle {
  font-size: 1.15rem;
  margin: 0;
  color: #f7deb8;
}

/* SOBRE ANIMADO */
.envelope {
  position: relative;
  width: 260px;
  height: 170px;
  cursor: pointer;
  margin: 0.8rem 0;
  transition: transform 0.3s ease;
}

.envelope:hover {
  transform: translateY(-4px);
}

.envelope-body {
  position: absolute;
  inset: 0;
  background: #f5e1c8;
  border-radius: 10px;
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.45);
  z-index: 2;
}

.envelope-flap {
  position: absolute;
  top: 0;
  left: 0;
  width: 0;
  height: 0;
  border-left: 130px solid transparent;
  border-right: 130px solid transparent;
  border-top: 95px solid #e4c49a;
  transform-origin: top;
  transition: transform 0.6s ease;
  z-index: 4;
}

.envelope.open .envelope-flap {
  transform: rotateX(180deg);
  z-index: 1;
}

.envelope-letter-preview {
  position: absolute;
  left: 16px;
  right: 16px;
  bottom: 12px;
  height: 130px;
  background: #fffaf3;
  color: #4a3728;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Caveat', cursive;
  font-size: 2rem;
  transition: transform 0.7s ease 0.2s;
  z-index: 3;
}

.envelope.open .envelope-letter-preview {
  transform: translateY(-75px);
}

.wax-seal {
  position: absolute;
  top: 72px;
  left: 50%;
  transform: translateX(-50%);
  width: 44px;
  height: 44px;
  background: #b83b52;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 1.2rem;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.35);
  z-index: 5;
  transition: opacity 0.3s ease;
}

.envelope.open .wax-seal {
  opacity: 0;
}

/* CARTA FINAL */
.letter-paper {
  max-width: 500px;
  width: 100%;
  background: #fffaf3;
  color: #3a2d28;
  padding: 2rem 1.8rem;
  border-radius: 20px;
  border: 3px solid #e6c69c;
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.5);
  z-index: 2;
  margin-top: 1rem;
}

.letter-header {
  text-align: center;
  margin-bottom: 1.4rem;
}

.mini-cat {
  width: 68px;
  height: 68px;
  border-radius: 14px;
  border: 2px solid #d4ab79;
  object-fit: cover;
  image-rendering: pixelated;
  margin-bottom: 0.4rem;
}

.letter-header h1 {
  font-family: 'Caveat', cursive;
  font-size: 2.6rem;
  margin: 0;
  color: #3a261e;
}

.letter-date {
  font-size: 0.85rem;
  color: #8c7365;
  margin: 0.2rem 0 0;
}

.letter-body {
  line-height: 1.7;
  font-size: 1rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.paragraph {
  margin: 0;
  opacity: 0;
  animation: fadeInUp 0.6s ease forwards;
}

.letter-footer {
  margin-top: 2rem;
  text-align: right;
  font-family: 'Caveat', cursive;
  font-size: 1.8rem;
  color: #3a261e;
}

.letter-footer p {
  margin: 0;
}

.actions {
  margin-top: 1.2rem;
  text-align: center;
}

.replay-btn {
  font-family: 'Quicksand', sans-serif;
  font-size: 0.85rem;
  font-weight: 600;
  background: #f3e2ce;
  color: #5c4335;
  border: none;
  padding: 0.55rem 1.2rem;
  border-radius: 999px;
  cursor: pointer;
}

/* PARTÍCULAS Y TRANSICIONES */
.particle {
  position: fixed;
  pointer-events: none;
  font-size: 1.4rem;
  transform: translate(-50%, -50%);
  animation: floatUp 1.1s ease-out forwards;
  z-index: 20;
}

@keyframes floatUp {
  0% { opacity: 1; transform: translate(-50%, -50%) scale(0.8); }
  100% { opacity: 0; transform: translate(-50%, -140px) scale(1.3); }
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.fade-scale-enter-active,
.fade-scale-leave-active {
  transition: all 0.4s ease;
}

.fade-scale-enter-from,
.fade-scale-leave-to {
  opacity: 0;
  transform: scale(0.95);
}
</style>