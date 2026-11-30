<template>
  <div v-if="$slidev.nav.currentPage > 1 && $slidev.nav.currentPage < $slidev.nav.total" class="pageno">
    {{ String($slidev.nav.currentPage).padStart(2, '0') }}<span> / {{ $slidev.nav.total }}</span>
  </div>
</template>
