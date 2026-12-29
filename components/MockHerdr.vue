<script setup lang="ts">
const panes = [
  { branch: 'recordatorios', status: 'Trabajando', tone: 'allow', out: 'Escribiendo tests…' },
  { branch: 'arreglo-login', status: 'Te espera', tone: 'ask', out: '¿Hago push? (s/n)' },
  { branch: 'docs-api', status: 'Libre', tone: 'idle', out: 'Listo. 3 archivos.' },
]
</script>

<template>
  <div class="mock" role="img" aria-label="Tres agentes, cada uno en su rama: uno trabajando, uno esperando respuesta y uno libre">
    <div class="mock-head">3 agentes</div>
    <div class="mock-body">
      <div v-for="p in panes" :key="p.branch" class="pane" :class="{ waiting: p.tone === 'ask' }">
        <div class="top">
          <strong>{{ p.branch }}</strong>
          <span :class="p.tone">● {{ p.status }}</span>
        </div>
        <div class="mock-mono out">{{ p.out }}</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.pane { border: 1.5px solid var(--line); border-radius: 8px; padding: 10px 14px; }
.pane + .pane { margin-top: 10px; }
.waiting { border-color: var(--ask); background: #fbf5e9; }
.top { display: flex; justify-content: space-between; }
.idle { color: var(--muted); font-weight: 680; }
.out { color: var(--muted); margin-top: 5px; }
</style>
