<template>
  <div v-if="!['cover', 'agenda'].includes($nav.currentLayout)" class="page-no">{{ $nav.currentPage }}</div>
</template>

<style scoped>
.page-no { position: absolute; right: 28px; bottom: 18px; font: 500 14px var(--sans); color: var(--muted); }
</style>
