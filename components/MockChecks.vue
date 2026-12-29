<script setup lang="ts">
const checks = [
  { name: 'Lint', note: 'Pasó', tone: 'allow', icon: 'M5.5 10.5l3 3 6-7' },
  { name: 'Tests', note: '1 falló', tone: 'deny', icon: 'M6.5 6.5l7 7m0-7l-7 7' },
  { name: 'Build', note: 'No corrió', tone: 'skipped', icon: 'M6 10h8' },
]
</script>

<template>
  <div class="mock" role="img" aria-label="CI de un PR: lint pasó, un test falló, el build no corrió y el merge está bloqueado">
    <div class="mock-head">CI del PR</div>
    <div v-for="c in checks" :key="c.name" class="check">
      <svg viewBox="0 0 20 20" :class="c.tone" aria-hidden="true">
        <circle cx="10" cy="10" r="9" fill="currentColor" />
        <path :d="c.icon" fill="none" stroke="#fff" stroke-width="2" />
      </svg>
      <strong>{{ c.name }}</strong>
      <span>{{ c.note }}</span>
    </div>
    <div class="mock-body"><div class="merge">Merge bloqueado</div></div>
  </div>
</template>

<style scoped>
.check { display: flex; align-items: center; gap: 12px; padding: 12px 16px; border-bottom: 1px solid var(--line); }
.check svg { width: 22px; flex: none; }
.skipped { color: #8a999d; }
.check span { margin-left: auto; color: var(--muted); }
.merge { text-align: center; padding: 10px; border-radius: 7px; background: #e9eded; color: var(--muted); font-weight: 680; }
</style>
