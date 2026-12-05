<script setup lang="ts">
import { ref, watch, onBeforeUnmount } from 'vue'
const props = withDefaults(defineProps<{ src: string; poster?: string; active?: boolean; print?: boolean }>(), { active: false, print: false })
const el = ref<HTMLVideoElement | null>(null)
const isStatic = typeof window !== 'undefined' && /print|export/.test(location.href)
const base = (import.meta as any).env?.BASE_URL ?? '/'
const url = (p?: string) => p ? (/^https?:/.test(p) ? p : base + p.replace(/^\//, '')) : undefined
watch(() => props.active, (a) => {
  const v = el.value
  if (!v) return
  if (a) { v.play().catch(() => {}) } else { v.pause() }
})
onBeforeUnmount(() => el.value?.pause())
</script>
<template>
  <div class="demo-video">
    <template v-if="print || isStatic">
      <img :src="url(poster)" alt="系統操作展示影片的畫面" />
      <span class="demo-play"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z" /></svg></span>
    </template>
    <video v-else ref="el" :src="url(src)" :poster="url(poster)" controls preload="auto" playsinline />
  </div>
</template>
