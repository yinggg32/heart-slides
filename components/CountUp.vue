<script setup lang="ts">
import { ref, watch, onBeforeUnmount } from 'vue'
const props = withDefaults(defineProps<{ to: number; decimals?: number; duration?: number; play?: boolean; suffix?: string; sep?: boolean }>(),
  { decimals: 0, duration: 1300, play: true, suffix: '', sep: false })
const isStatic = typeof window !== 'undefined' && (/print|export/.test(location.href) || window.matchMedia?.('(prefers-reduced-motion: reduce)').matches)
const v = ref(props.to)
let raf = 0
function run() {
  cancelAnimationFrame(raf)
  const t0 = performance.now()
  const step = (t: number) => {
    const k = Math.min(1, (t - t0) / props.duration)
    v.value = props.to * (1 - Math.pow(1 - k, 3))
    if (k < 1) raf = requestAnimationFrame(step)
  }
  raf = requestAnimationFrame(step)
}
watch(() => props.play, (p) => { if (isStatic) { v.value = props.to; return } if (p) { v.value = 0; run() } }, { immediate: true })
onBeforeUnmount(() => cancelAnimationFrame(raf))
const fmt = (x: number) => (props.sep ? x.toLocaleString('en-US', { minimumFractionDigits: props.decimals, maximumFractionDigits: props.decimals }) : x.toFixed(props.decimals)) + props.suffix
</script>
<template><span class="countup">{{ fmt(v) }}</span></template>
