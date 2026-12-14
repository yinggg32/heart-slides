<script setup lang="ts">
import { ref, reactive, watch, onBeforeUnmount, nextTick } from 'vue'

const props = defineProps<{ play?: boolean; static?: boolean }>()
const isStatic = typeof window !== 'undefined' && /print|export/.test(location.href)

// starts from the ciphertext with the record written in; 't' = slot holding a bit, 'm' = original B (marked)
const cells: [string, string][] = [['q', ''], ['A', 't'], ['z', ''], ['B', 'm'], ['k', ''], ['A', 't'], ['r', ''], ['A', 't'], ['7', ''], ['A', 't'], ['m', '']]
const bits = [1, 0, 1, 1]
const targets = [1, 5, 7, 9]

const st = reactive({ mark: true, scan: -1, back: Array(11).fill(false) as boolean[], tok: bits.map(() => 'hidden') as string[], got: bits.map(() => false) as boolean[], ok: false })
const cellEls = ref<HTMLElement[]>([])
const slotEls = ref<HTMLElement[]>([])
const geo = reactive({ cells: [] as number[], top: 0, w: 0, h: 0, slots: [] as { x: number; y: number; w: number; h: number }[] })
let timers: number[] = []

function measure() {
  const c = cellEls.value
  if (!c.length) return
  geo.cells = c.map(e => e.offsetLeft)
  geo.top = c[0].offsetTop
  geo.w = c[0].offsetWidth
  geo.h = c[0].offsetHeight
  geo.slots = slotEls.value.map(e => ({ x: e.offsetLeft, y: e.offsetTop, w: e.offsetWidth, h: e.offsetHeight }))
}
function clear() { timers.forEach(t => clearTimeout(t)); timers = [] }
function reset() { clear(); st.mark = true; st.scan = -1; st.back = Array(11).fill(false); st.tok = bits.map(() => 'hidden'); st.got = bits.map(() => false); st.ok = false }
function finalState() { clear(); st.mark = false; st.scan = -1; st.back = cells.map((_, i) => targets.includes(i)); st.tok = bits.map(() => 'gone'); st.got = bits.map(() => true); st.ok = true }
function run() {
  reset(); measure()
  const T = (ms: number, f: () => void) => timers.push(window.setTimeout(f, ms / 2))  // 動畫速度 ×2
  T(250, () => { st.scan = 0 })
  bits.forEach((_, i) => {
    const t0 = 700 + i * 1500, c = targets[i]
    T(t0, () => { st.scan = c })
    T(t0 + 300, () => { st.tok[i] = 'out' })          // bit rises out of the cell
    T(t0 + 550, () => { st.back[c] = true })          // cell turns back into A
    T(t0 + 800, () => { st.tok[i] = 'fly' })          // bit flies back to the record
    T(t0 + 1450, () => { st.tok[i] = 'gone'; st.got[i] = true })
  })
  const tEnd = 700 + bits.length * 1500
  T(tEnd, () => { st.scan = 3 })
  T(tEnd + 400, () => { st.mark = false })            // remove the mark: B is back to normal
  T(tEnd + 900, () => { st.scan = -1; st.ok = true })
}
watch(() => props.play, (p) => {
  if (isStatic || props.static) { finalState(); return }
  if (p) nextTick(run); else reset()
}, { immediate: true })
onBeforeUnmount(clear)

function letter(i: number) {
  const [ch, k] = cells[i]
  if (k === 't' && !st.back[i]) return bits[targets.indexOf(i)] ? 'B' : 'A'
  return ch
}
function cellClass(i: number) {
  const k = cells[i][1]
  if (k === 't') return st.back[i] ? 'a land' : (bits[targets.indexOf(i)] ? 'w1' : 'w0')
  if (k === 'm') return st.mark ? 'b hl' : 'b'
  return ''
}
function tokStyle(i: number) {
  const g = geo.slots[i]
  if (!g || !geo.cells.length) return { opacity: 0 }
  const c = targets[i]
  const dx = geo.cells[c] + geo.w / 2 - (g.x + g.w / 2)
  const base = { left: g.x + 'px', top: g.y + 'px', width: g.w + 'px', height: g.h + 'px' }
  const s = st.tok[i]
  if (s === 'hidden') return { ...base, opacity: 0, transform: `translate(${dx}px, ${geo.top + geo.h / 2 - g.y - g.h / 2}px) scale(.4)`, transition: 'none' }
  if (s === 'out') return { ...base, opacity: 1, transform: `translate(${dx}px, ${geo.top - 34 - g.y - g.h / 2}px) scale(2.2)`, transition: 'transform .23s ease-out, opacity .1s' }
  if (s === 'fly') return { ...base, opacity: 1, transform: 'none', transition: 'transform .33s cubic-bezier(.45,.05,.3,1)' }
  return { ...base, opacity: 0, transform: 'none', transition: 'none' }
}
const scanStyle = () => st.scan < 0 || !geo.cells.length
  ? { opacity: 0 }
  : { opacity: 1, left: geo.cells[st.scan] - 5 + 'px', top: geo.top - 5 + 'px', width: geo.w + 10 + 'px', height: geo.h + 10 + 'px' }
</script>

<template>
  <div class="rdh-row rdh-embed rdh-restore">
    <span class="lbl">取出紀錄 <span class="ghosts"><b v-for="(b, i) in bits" :key="i" ref="slotEls" :class="{ got: st.got[i] }">{{ b }}</b></span></span>
    <code class="chars"><i v-for="(c, i) in cells" :key="i" ref="cellEls" :class="cellClass(i)">{{ letter(i) }}</i></code>
    <span class="ok" :style="{ opacity: st.ok ? 1 : 0, transition: 'opacity .2s' }">取出 1011，密文還原後與原始密文完全相同</span>
    <div class="scan" :style="scanStyle()"></div>
    <b v-for="(b, i) in bits" :key="'t' + i" class="tok" :style="tokStyle(i)">{{ b }}</b>
  </div>
</template>

<style>
.rdh-embed.rdh-restore .ghosts b { color: transparent; border-bottom: 2px solid #B9C0C8; min-width: .7em; text-align: center; }
.rdh-embed.rdh-restore .ghosts b.got { color: var(--heart); border-bottom-color: var(--heart); }
</style>
