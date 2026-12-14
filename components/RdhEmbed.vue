<script setup lang="ts">
import { ref, reactive, watch, onBeforeUnmount, nextTick } from 'vue'

const props = defineProps<{ play?: boolean; static?: boolean; finish?: boolean }>()
const isStatic = typeof window !== 'undefined' && /print|export/.test(location.href)

// original ciphertext; 't' = A slot that receives a bit, 'm' = B already there (gets marked)
const cells: [string, string][] = [['q', ''], ['A', 't'], ['z', ''], ['B', 'm'], ['k', ''], ['A', 't'], ['r', ''], ['A', 't'], ['7', ''], ['A', 't'], ['m', '']]
const bits = [1, 0, 1, 1]
const targets = [1, 5, 7, 9]

const st = reactive({ mark: false, scan: -1, done: Array(11).fill(false) as boolean[], tok: bits.map(() => 'home') as string[] })
const cellEls = ref<HTMLElement[]>([])
const ghostEls = ref<HTMLElement[]>([])
const geo = reactive({ cells: [] as number[], top: 0, w: 0, h: 0, ghosts: [] as { x: number; y: number; w: number; h: number }[] })
let timers: number[] = []

function measure() {
  const c = cellEls.value
  if (!c.length) return
  geo.cells = c.map(e => e.offsetLeft)
  geo.top = c[0].offsetTop
  geo.w = c[0].offsetWidth
  geo.h = c[0].offsetHeight
  geo.ghosts = ghostEls.value.map(e => ({ x: e.offsetLeft, y: e.offsetTop, w: e.offsetWidth, h: e.offsetHeight }))
}
function clear() { timers.forEach(t => clearTimeout(t)); timers = [] }
function reset() { clear(); st.mark = false; st.scan = -1; st.done = Array(11).fill(false); st.tok = bits.map(() => 'home') }
function finalState() { clear(); st.mark = true; st.scan = -1; st.done = cells.map((_, i) => targets.includes(i)); st.tok = bits.map(() => 'gone') }
function run() {
  reset(); measure()
  const T = (ms: number, f: () => void) => timers.push(window.setTimeout(f, ms / 2))  // 動畫速度 ×2
  // 1. scan for B that is already there and mark it with the highlighter
  T(300, () => { st.scan = 0 })
  T(650, () => { st.scan = 3 })
  T(1100, () => { st.mark = true })
  // 2. each bit flies to the next A, drops in, disappears, and the cell changes
  bits.forEach((_, i) => {
    const t0 = 1800 + i * 1500, c = targets[i]
    T(t0, () => { st.scan = c })
    T(t0 + 250, () => { st.tok[i] = 'fly' })
    T(t0 + 950, () => { st.tok[i] = 'drop' })
    T(t0 + 1300, () => { st.tok[i] = 'gone'; st.done[c] = true })
  })
  T(1800 + bits.length * 1500, () => { st.scan = -1 })
}
watch(() => props.play, (p) => {
  if (isStatic || props.static) { finalState(); return }
  if (p && props.finish) { finalState(); return }
  if (p) nextTick(run); else reset()
}, { immediate: true })
// a later click (extract row) must never overlap: jump straight to the finished state
watch(() => props.finish, (f) => { if (f) finalState() })
onBeforeUnmount(clear)

function letter(i: number) {
  const [ch, k] = cells[i]
  if (k === 't' && st.done[i]) return bits[targets.indexOf(i)] ? 'B' : 'A'
  return ch
}
function cellClass(i: number) {
  const k = cells[i][1]
  if (k === 't') return st.done[i] ? (bits[targets.indexOf(i)] ? 'w1 land' : 'w0 land') : 'a slot'
  if (k === 'm') return st.mark ? 'b hl' : 'b'
  return ''
}
function tokStyle(i: number) {
  const g = geo.ghosts[i]
  if (!g || !geo.cells.length) return { opacity: 0 }
  const c = targets[i]
  const dx = geo.cells[c] + geo.w / 2 - (g.x + g.w / 2)
  const base = { left: g.x + 'px', top: g.y + 'px', width: g.w + 'px', height: g.h + 'px' }
  const s = st.tok[i]
  if (s === 'fly') return { ...base, opacity: 1, transform: `translate(${dx}px, ${geo.top - 34 - g.y - g.h / 2}px) scale(2.2)`, transition: 'transform .35s cubic-bezier(.45,.05,.3,1)' }
  if (s === 'drop') return { ...base, opacity: 0, transform: `translate(${dx}px, ${geo.top + geo.h / 2 - g.y - g.h / 2}px) scale(.5)`, transition: 'transform .18s ease-in, opacity .18s ease-in' }
  return { ...base, opacity: 0, transform: 'none', transition: 'none' }
}
const scanStyle = () => st.scan < 0 || !geo.cells.length
  ? { opacity: 0 }
  : { opacity: 1, left: geo.cells[st.scan] - 5 + 'px', top: geo.top - 5 + 'px', width: geo.w + 10 + 'px', height: geo.h + 10 + 'px' }
</script>

<template>
  <div class="rdh-row rdh-embed">
    <span class="lbl">寫入紀錄 <span class="ghosts"><b v-for="(b, i) in bits" :key="i" ref="ghostEls" :class="{ live: st.tok[i] === 'home' }">{{ b }}</b></span></span>
    <code class="chars"><i v-for="(c, i) in cells" :key="i" ref="cellEls" :class="cellClass(i)">{{ letter(i) }}</i></code>
    <div class="scan" :style="scanStyle()"></div>
    <b v-for="(b, i) in bits" :key="'t' + i" class="tok" :style="tokStyle(i)">{{ b }}</b>
  </div>
</template>

<style>
.rdh-embed { position: relative; }
.rdh-embed .ghosts { display: inline-flex; gap: .3em; margin-left: .25em; }
.rdh-embed .ghosts b { font-family: var(--mono); font-weight: 700; color: var(--muted); transition: color .15s; }
.rdh-embed .ghosts b.live { color: var(--heart); }
.rdh-embed .chars i { transition: background-color .15s, color .15s, border-color .15s; }
.rdh-embed .chars i.slot { border: 2px dashed var(--cipher) !important; }
.rdh-embed .chars i.hl { background: linear-gradient(transparent 18%, rgba(214, 48, 64, .32) 18%, rgba(214, 48, 64, .32) 84%, transparent 84%) !important; border-color: var(--heart) !important; color: var(--heart) !important; }
.rdh-embed .chars i.land { animation: rdh-land .23s ease-out; }
@keyframes rdh-land { 0% { transform: rotateY(90deg) scale(1.1); } 60% { transform: rotateY(0) scale(1.12); } 100% { transform: none; } }
.rdh-embed .scan { position: absolute; border: 3px solid var(--heart); border-radius: 8px; pointer-events: none; transition: left .2s ease, top .2s ease, opacity .15s; }
.rdh-embed .tok { position: absolute; display: grid; place-items: center; font-family: var(--mono); font-weight: 700; color: var(--heart); pointer-events: none; z-index: 2; }
</style>
