<template>
  <div class="page">
    <img class="bg" src="@/assets/images/BG.webp" alt="" />

    <img src="@/assets/images/SpinEmpireLogo.png" alt="SpinEmpire" class="logo" />

    <div class="wheel-container">
      <img
        src="@/assets/images/CatWheel.webp"
        alt=""
        class="cat-wheel"
      />
      <div class="wheel-stage">
        <canvas ref="wheelCanvas" :width="SIZE" :height="SIZE" class="wheel-canvas" />
      </div>
      <div class="wheel-pointer">
        <img src="@/assets/images/Arrow.png" alt="" class="pointer-img" />
      </div>
    </div>

    <button class="spin-btn" @click="spinWheel">
      <span class="spin-btn-label">{{ uiTexts.spinNow }}</span>
      <img src="@/assets/images/spin.png" alt="" class="spin-btn-icon" />
    </button>


    <div v-if="showResult" class="result-modal" @click="showResult = false">
      <div class="prize-burst" aria-hidden="true">
        <span v-for="item in burstItems" :key="item.id" class="burst-item" :style="item.style" />
      </div>
      <div class="result-box" @click.stop>
        <p class="result-title">{{ uiTexts.title }}</p>
        <img :src="chestImg" alt="" class="result-chest" />
        <p class="result-prize">{{ resultPrize }}</p>
        <button class="result-ok" @click="showResult = false">{{ uiTexts.receive }}</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import chestImg from '@/assets/images/chest.png'

const BASE_SIZE = 500
const BASE_RADIUS = 244
const BASE_OUTER_R = BASE_RADIUS - 2
const BASE_CORNER_R = 10
const SECTORS = 8
const SPIN_DURATION = 4000
const EASE_OUT = (t: number) => 1 - (1 - t) ** 3

const dpr = ref(1)
const SIZE = computed(() => BASE_SIZE * dpr.value)
const RADIUS = computed(() => BASE_RADIUS * dpr.value)
const OUTER_R = computed(() => BASE_OUTER_R * dpr.value)
const CORNER_R = computed(() => BASE_CORNER_R * dpr.value)

type LocalizedTexts = {
  prizes: string[]
  spinNow: string
  receive: string
  title: string
}

const localizedTexts: Record<string, LocalizedTexts> = {
  EN: {
    prizes: ['5 Coins', '100 €', '10 FS', '100% Bonus', '100 FS', '500 €', '50 FS', '100 € + 100 FS + 10 Coins'],
    spinNow: 'Spin Now',
    receive: 'Receive',
    title: 'You won!',
  },
  DE: {
    prizes: ['5 Münzen', '100 €', '10 FS', '100% Bonus', '100 FS', '500 €', '50 FS', '100 € + 100 FS + 10 Münzen'],
    spinNow: 'Jetzt drehen',
    receive: 'Erhalten',
    title: 'Du hast gewonnen!',
  },
  CA: {
    prizes: ['5 Coins', 'CA$250', '10 FS', '100% Bonus', '100 FS', 'CA$750', '50 FS', 'CA$250 + 100 FS + 10 Coins'],
    spinNow: 'Spin Now',
    receive: 'Receive',
    title: 'You won!',
  },
  AU: {
    prizes: ['5 Coins', 'AU$250', '10 FS', '100% Bonus', '100 FS', 'AU$750', '50 FS', 'AU$250 + 100 FS + 10 Coins'],
    spinNow: 'Spin Now',
    receive: 'Receive',
    title: 'You won!',
  },
  DK: {
    prizes: ['5 Mønter', '100 €', '10 FS', '100% Bonus', '100 FS', '500 €', '50 FS', '100 € + 100 FS + 10 Mønter'],
    spinNow: 'Drej nu',
    receive: 'Modtag',
    title: 'Du har vundet!',
  },
  ES: {
    prizes: ['5 Monedas', '100 €', '10 Giros', '100% de bono', '100 Giros', '500 €', '50 Giros', '100 € + 100 Giros + 10 Monedas'],
    spinNow: 'Gira ahora',
    receive: 'Recoge',
    title: '¡Has ganado!',
  },
  CH: {
    prizes: ['5 Münzen', '125 CHF', '10 FS', '100% Bonus', '100 FS', '500 CHF', '50 FS', '125 CHF + 100 FS + 10 Münzen'],
    spinNow: 'Jetzt drehen',
    receive: 'Einsammeln',
    title: 'Du hast gewonnen!',
  },
  IT: {
    prizes: ['5 Monete', '100 €', '10 Giri', '100% Bonus', '100 Giri', '500 €', '50 Giri', '100 € + 100 Giri + 10 Monete'],
    spinNow: 'Gira ora',
    receive: 'Riscatta',
    title: 'Hai vinto!',
  },
  PL: {
    prizes: ['5 Monet', '400 zł', '10 Spinów', '100% Bonusu', '100 Spinów', '2.000 zł', '50 Spinów', '400 zł + 100 Spinów + 10 Monet'],
    spinNow: 'Zakręć teraz',
    receive: 'Odbierz',
    title: 'Wygrałeś!',
  },
}

const localeKey = ref<keyof typeof localizedTexts>('EN')
const uiTexts = computed(() => localizedTexts[localeKey.value])
const prizes = computed(() => uiTexts.value.prizes)

const wheelCanvas = ref<HTMLCanvasElement | null>(null)
const isSpinning = ref(false)
const showResult = ref(false)
const resultPrize = ref('')
type BurstItem = { id: number, style: string }
const burstItems = ref<BurstItem[]>([])

let rotation = 0
let rotStart = 0
let rotTarget = 0
let animStart = 0
let rafId = 0

function drawWheel(rot: number) {
  const canvas = wheelCanvas.value
  if (!canvas) return
  const ctx = canvas.getContext('2d', { alpha: true, desynchronized: true, willReadFrequently: false })!
  
  const size = SIZE.value
  const radius = RADIUS.value
  const outerR = OUTER_R.value
  const cornerR = CORNER_R.value
  
  ctx.imageSmoothingEnabled = true
  ctx.imageSmoothingQuality = 'high'
  ctx.clearRect(0, 0, size, size)

  const cx = size / 2
  const cy = size / 2
  const step = (Math.PI * 2) / SECTORS
  const offset = -Math.PI / 2 + (rot * Math.PI) / 180

  for (let i = 0; i < SECTORS; i++) {
    const start = offset + i * step
    const end = offset + (i + 1) * step
    const mid = (start + end) / 2

    const cosS = Math.cos(start), sinS = Math.sin(start)
    const cosE = Math.cos(end), sinE = Math.sin(end)
    const cosMid = Math.cos(mid), sinMid = Math.sin(mid)

    const P1x = cx + outerR * cosS, P1y = cy + outerR * sinS
    const P2x = cx + outerR * cosE, P2y = cy + outerR * sinE

    const isLight = i % 2 === 0

    const grad = ctx.createLinearGradient(
      cx + outerR * cosMid, cy + outerR * sinMid,
      cx, cy,
    )
    if (isLight) {
      grad.addColorStop(0, '#951425')
      grad.addColorStop(0.4704, '#FB213E')
      grad.addColorStop(1, '#FB213E')
    } else {
      grad.addColorStop(0, '#600511')
      grad.addColorStop(0.4704, '#C61930')
      grad.addColorStop(1, '#C61930')
    }

    ctx.beginPath()
    ctx.moveTo(cx, cy)
    ctx.lineTo(cx + (outerR - cornerR) * cosS, cy + (outerR - cornerR) * sinS)
    ctx.arcTo(P1x, P1y, P1x - cornerR * sinS, P1y + cornerR * cosS, cornerR)
    ctx.arc(cx, cy, outerR, start + cornerR / outerR, end - cornerR / outerR)
    ctx.arcTo(P2x, P2y, P2x - cornerR * cosE, P2y - cornerR * sinE, cornerR)
    ctx.closePath()

    ctx.fillStyle = grad
    ctx.fill()

    const borderGrad = ctx.createLinearGradient(
      cx + (outerR * 0.5) * (-sinMid), cy + (outerR * 0.5) * cosMid,
      cx + (outerR * 0.5) * sinMid, cy + (outerR * 0.5) * (-cosMid),
    )
    if (isLight) {
      borderGrad.addColorStop(0, '#880819')
      borderGrad.addColorStop(0.4984, '#F4213D')
      borderGrad.addColorStop(1, '#FF314C')
    } else {
      borderGrad.addColorStop(0, 'rgba(136, 8, 25, 0.48)')
      borderGrad.addColorStop(0.3314, 'rgba(136, 8, 25, 0.48)')
      borderGrad.addColorStop(0.792, 'rgba(244, 33, 61, 0.48)')
      borderGrad.addColorStop(1, 'rgba(255, 49, 76, 0.48)')
    }
    ctx.strokeStyle = borderGrad
    ctx.lineWidth = 2 * dpr.value
    ctx.stroke()
  }

  ctx.textAlign = 'center'
  ctx.textBaseline = 'middle'
  for (let i = 0; i < SECTORS; i++) {
    const mid = offset + (i + 0.5) * step
    const tx = cx + radius * 0.8 * Math.cos(mid)
    const ty = cy + radius * 0.8 * Math.sin(mid)
    ctx.save()
    ctx.translate(tx, ty)
    const sectorAngleDeg = (mid * 180) / Math.PI
    ctx.rotate(((sectorAngleDeg + 90) * Math.PI) / 180)
    const fontSize = 22 * dpr.value
    ctx.font = `italic 800 ${fontSize}px Mulish, sans-serif`
    ctx.shadowColor = 'transparent'
    ctx.shadowBlur = 0
    ctx.shadowOffsetX = 0
    ctx.shadowOffsetY = 0
    ctx.translate(0, -fontSize * 0.25)

    const text = String(prizes.value[i] ?? '').trim()
    const lower = text.toLowerCase()
    const percentMatch = text.match(/(\+\d+%)/)
    const percent = percentMatch?.[1] ?? ''

    const lines = text.includes(' + ')
      ? text.split(' + ').map((part, idx) => (idx === 0 ? part : `+ ${part}`))
      : lower.includes('to deposit') && (percent === '+20%' || percent === '+40%')
        ? [percent, 'to deposit']
        : [text]

    const lineHeight = fontSize * 0.95
    const yStart = -((lines.length - 1) * lineHeight) / 2

    const fillGrad = ctx.createLinearGradient(0, -fontSize / 2, 0, fontSize / 2)
    fillGrad.addColorStop(0, '#FFFFFF')
    fillGrad.addColorStop(1, '#FFCF68')
    ctx.fillStyle = fillGrad

    for (let lineIdx = 0; lineIdx < lines.length; lineIdx++) {
      ctx.fillText(lines[lineIdx], 0, yStart + lineIdx * lineHeight)
    }
    ctx.restore()
  }
}

let idleRafId = 0
let idleStart = 0
const IDLE_PERIOD = 2400
let lastIdleAngle = 0

function idleFrame() {
  if (isSpinning.value) return
  const t = ((performance.now() - idleStart) % IDLE_PERIOD) / IDLE_PERIOD
  const angle = Math.max(0, Math.sin(t * Math.PI * 2)) * 14
  if (Math.abs(angle - lastIdleAngle) > 0.1) {
    lastIdleAngle = angle
    drawWheel(rotation + angle)
  }
  idleRafId = requestAnimationFrame(idleFrame)
}

function startIdle() {
  if (idleRafId) cancelAnimationFrame(idleRafId)
  idleStart = performance.now()
  idleRafId = requestAnimationFrame(idleFrame)
}

function stopIdle() {
  if (idleRafId) cancelAnimationFrame(idleRafId)
  idleRafId = 0
}

function tick() {
  const elapsed = performance.now() - animStart
  if (elapsed >= SPIN_DURATION) {
    rotation = rotTarget
    drawWheel(rotation)
    isSpinning.value = false
    createBurst()
    showResult.value = true
    setTimeout(startIdle, 600)
    return
  }
  const t = EASE_OUT(elapsed / SPIN_DURATION)
  rotation = rotStart + (rotTarget - rotStart) * t
  drawWheel(rotation)
  rafId = requestAnimationFrame(tick)
}

function spinWheel() {
  if (isSpinning.value) return
  stopIdle()
  const winner = SECTORS - 1
  resultPrize.value = prizes.value[winner]
  const secAngle = 360 / SECTORS
  let target = -winner * secAngle - secAngle / 2
  target = ((target % 360) + 360) % 360
  const cur = ((rotation % 360) + 360) % 360
  const delta = (target - cur + 360) % 360
  rotStart = rotation
  rotTarget = rotation + delta + (Math.floor(Math.random() * 3) + 4) * 360
  animStart = performance.now()
  isSpinning.value = true
  rafId = requestAnimationFrame(tick)
}

function createBurst() {
  burstItems.value = Array.from({ length: 22 }, (_, idx) => {
    const angle = (360 / 22) * idx + Math.random() * 10
    const distance = 240 + Math.random() * 220
    const size = 8 + Math.random() * 10
    const delay = Math.random() * 180
    const duration = 900 + Math.random() * 550
    const hue = 42 + Math.random() * 22
    return {
      id: idx + Date.now(),
      style: `--angle:${angle}deg;--distance:${distance}px;--size:${size}px;--delay:${delay}ms;--duration:${duration}ms;--hue:${hue};`,
    }
  })
}

onMounted(() => {
  dpr.value = window.devicePixelRatio || 1
  
  const forceLocale = new URLSearchParams(window.location.search).get('lang') || ''
  const forceNormalized = forceLocale.trim()
  if (forceNormalized) {
    const [forceLangRaw, forceRegionRaw] = forceNormalized.split('-')
    const forceLang = (forceLangRaw || '').toLowerCase()
    const forceRegion = (forceRegionRaw || forceLangRaw || '').toUpperCase()

    if (localizedTexts[forceRegion]) localeKey.value = forceRegion as keyof typeof localizedTexts
    else if (forceLang === 'de') localeKey.value = 'DE'
    else if (forceLang === 'da') localeKey.value = 'DK'
    else if (forceLang === 'es') localeKey.value = 'ES'
    else if (forceLang === 'it') localeKey.value = 'IT'
    else if (forceLang === 'pl') localeKey.value = 'PL'
  }

  const locale = navigator.language || ''
  const [langRaw, regionRaw] = locale.split('-')
  const lang = (langRaw || '').toLowerCase()
  const region = (regionRaw || '').toUpperCase()

  if (!forceNormalized) {
    if (region && localizedTexts[region]) localeKey.value = region as keyof typeof localizedTexts
    else if (lang === 'de') localeKey.value = 'DE'
    else if (lang === 'da') localeKey.value = 'DK'
    else if (lang === 'es') localeKey.value = 'ES'
    else if (lang === 'it') localeKey.value = 'IT'
    else if (lang === 'pl') localeKey.value = 'PL'
  }

  drawWheel(rotation)
  setTimeout(startIdle, 800)
})

onBeforeUnmount(() => {
  if (rafId) cancelAnimationFrame(rafId)
  stopIdle()
})
</script>

<style scoped>
.page {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

.bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: 0;
}

.logo {
  position: absolute;
  top: 16px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 9;
  max-width: 114px;
  height: 45px;
  pointer-events: none;
}

.wheel-container {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 1;
  width: calc(22vw - 60px);
  height: calc(22vw - 60px);
}

@media (max-aspect-ratio: 16/9) {
  .wheel-container {
    width: calc(40vh - 70px);
    height: calc(40vh - 70px);
  }
}

@media (max-aspect-ratio: 16/9) and (max-width: 480px) {
  .wheel-container {
    width: calc(40vh - 50px);
    height: calc(40vh - 50px);
  }
}

.wheel-canvas {
  display: block;
  width: 100%;
  height: 100%;
  z-index: 0;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.wheel-stage {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 92%;
  height: 92%;
  z-index: 2;
  pointer-events: none;
  will-change: transform;
}

.cat-wheel {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: contain;
  z-index: 1;
  pointer-events: none;
  transform: scale(2.6);
  transform-origin: center;
}

.wheel-pointer {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 12;
  /* 32% от ширины wheel-stage (54% от wheel-container) */
  width: 29%;
  aspect-ratio: 111.375 / 158.625;
  pointer-events: none;
}

.pointer-img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}


.spin-btn {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  top: calc(50% + (22vw - 60px) / 2 + 63px);
  z-index: 2;
  padding: 24px 48px;
  border-radius: 32px;
  border: 2px solid transparent;
  background:
    linear-gradient(#FB213E, #FB213E) padding-box,
    linear-gradient(180deg, #FFD97A 0%, #FF8C42 50%, #FFD97A 100%) border-box;
  box-shadow: 0px 8px 33.2px 0px rgba(251, 33, 62, 0.32), 0 0 0 4px rgba(255, 180, 60, 0.18), 0 0 24px 6px rgba(255, 185, 50, 0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  color: #fff;
  cursor: pointer;
  max-width: 300px;
  width: 100%;
}

.spin-btn-label {
  font-family: Mulish, serif;
  font-weight: 700;
  font-style: normal;
  font-size: 28px;
  line-height: 28px;
  letter-spacing: 0;
  color: inherit;
}

@media (max-aspect-ratio: 16/9) {
  .spin-btn {
    top: calc(50% + (40vh - 70px) / 2 + 63px);
  }
}

@media (max-aspect-ratio: 16/9) and (max-width: 480px) {
  .spin-btn {
    top: calc(50% + (40vh - 50px) / 2 + 63px);
  }
}

.spin-btn:hover {
  transform: translateX(-50%) translateY(-2px);
  box-shadow: 0px 12px 40px 0px rgba(251, 33, 62, 0.5);
}

.spin-btn:active {
  transform: translateX(-50%) translateY(0);
}

.spin-btn-icon {
  width: 24px;
  height: 24px;
  object-fit: contain;
  pointer-events: none;
}

.result-modal {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  backdrop-filter: blur(6px);
}

.prize-burst {
  position: absolute;
  inset: 0;
  z-index: 2;
  pointer-events: none;
  overflow: hidden;
}

.burst-item {
  position: absolute;
  top: 50%;
  left: 50%;
  width: var(--size);
  height: calc(var(--size) * 0.35);
  border-radius: 100px;
  background: hsl(var(--hue), 100%, 65%);
  box-shadow: 0 0 12px hsla(var(--hue), 100%, 65%, 0.75);
  transform: translate(-50%, -50%) rotate(var(--angle));
  animation: burstMove var(--duration) ease-out var(--delay) forwards;
}

.result-box {
  max-width: 480px;
  width: 100%;
  border-radius: 28px;
  padding: 28px 48px 48px 48px;
  gap: 28px;
  background: #171821cc;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  z-index: 1;
  animation: prizePopup 420ms cubic-bezier(.2, .84, .29, 1.2);
}

.result-title {
  color: #ffffff;
  font-family: Mulish, sans-serif;
  font-size: 24px;
  font-weight: 700;
  font-style: normal;
  text-align: center;
  letter-spacing: 0;
  line-height: 28px;
  margin: 0;
}

.result-prize {
  font-family: Mulish, sans-serif;
  font-weight: 800;
  font-style: italic;
  font-size: 48px;
  line-height: 48px;
  letter-spacing: -0.02em;
  text-align: center;
  margin: 0;
  background: linear-gradient(180deg, #FFFFFF 0%, #FFCF68 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: prizeGlow 1.2s ease-in-out infinite alternate;
}

.result-ok {
  margin-top: auto;
  width: 100%;
  height: 80px;
  border-radius: 32px;
  border: 2px solid transparent;
  cursor: pointer;
  background:
    linear-gradient(#fb213e, #fb213e) padding-box,
    linear-gradient(0deg, #ff4043, #ff4043),
    linear-gradient(180deg, rgba(255, 120, 127, 0) 0%, #ff787f 100%) border-box;
  box-shadow: 0px 8px 33.2px 0px #fb213e52;
  color: #ffffff;
  font-family: Mulish, sans-serif;
  font-weight: 700;
  font-style: normal;
  font-size: 28px;
  line-height: 28px;
  letter-spacing: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.result-chest {
  object-fit: contain;
  pointer-events: none;
  animation: chestPulse 950ms ease-out;
  max-width: 328px;
  width: 100%;
}

@media (max-width: 520px) {
  .result-box {
    width: calc(100vw - 40px);
    height: auto;
  }
}

@keyframes prizePopup {
  0% {
    transform: scale(0.72);
    opacity: 0;
  }
  75% {
    transform: scale(1.04);
    opacity: 1;
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}

@keyframes chestPulse {
  0% {
    transform: scale(0.86) rotate(-5deg);
    filter: drop-shadow(0 0 0 rgba(255, 208, 110, 0));
  }
  65% {
    transform: scale(1.08) rotate(2deg);
    filter: drop-shadow(0 0 22px rgba(255, 208, 110, 0.8));
  }
  100% {
    transform: scale(1) rotate(0deg);
    filter: drop-shadow(0 0 8px rgba(255, 208, 110, 0.45));
  }
}

@keyframes prizeGlow {
  0% {
    filter: drop-shadow(0 0 2px rgba(255, 207, 104, 0.2));
  }
  100% {
    filter: drop-shadow(0 0 12px rgba(255, 207, 104, 0.75));
  }
}

@keyframes burstMove {
  0% {
    opacity: 0;
    transform: translate(-50%, -50%) rotate(var(--angle)) translateX(0) scale(0.5);
  }
  12% {
    opacity: 1;
  }
  100% {
    opacity: 0;
    transform: translate(-50%, -50%) rotate(var(--angle)) translateX(var(--distance)) scale(0.35);
  }
}
</style>
