<script setup lang="ts">
// Horizontal step diagram. `loop` draws a return arrow from the last step to the first.
defineProps<{
  steps: { title: string; text?: string; code?: string }[]
  active?: number
  loop?: string
}>()
</script>

<template>
  <div class="flow">
    <div class="row">
      <template v-for="(s, i) in steps" :key="i">
        <svg v-if="i" class="arrow" viewBox="0 0 24 16" aria-hidden="true">
          <path d="M0 8h21M15 2l6 6-6 6" fill="none" stroke="currentColor" stroke-width="2" />
        </svg>
        <div class="step" :class="{ active: active === i }">
          <div class="title">{{ s.title }}</div>
          <div v-if="s.text" class="text">{{ s.text }}</div>
          <div v-if="s.code" class="cmd">{{ s.code }}</div>
        </div>
      </template>
    </div>
    <div v-if="loop" class="loop"><span>{{ loop }}</span></div>
  </div>
</template>

<style scoped>
.flow { margin: 26px 0; }
.row { display: flex; align-items: stretch; gap: 8px; }
.arrow { width: 22px; flex: none; align-self: center; color: var(--muted); }
.step { flex: 1 1 0; min-width: 0; background: var(--card); border: 1.5px solid var(--line); border-radius: 8px; padding: 18px 12px; }
.step.active { border-color: var(--accent); background: var(--tint); }
.title { font-weight: 680; font-size: 19px; line-height: 1.2; }
.text { font-size: 18px; line-height: 1.3; color: var(--muted); margin-top: 7px; }
.cmd { font-family: var(--mono); font-size: 13px; color: var(--accent); margin-top: 10px; white-space: nowrap; }
.loop { position: relative; height: 34px; margin: 0 9% 0; border: 2px solid var(--muted); border-top: 0; border-radius: 0 0 10px 10px; }
.loop::before { content: ''; position: absolute; left: -7px; top: 0; border: 6px solid transparent; border-top: 0; border-bottom: 9px solid var(--muted); }
.loop span { position: absolute; bottom: -13px; left: 50%; transform: translateX(-50%); background: var(--paper); padding: 0 12px; font-size: 16px; color: var(--muted); white-space: nowrap; }
</style>
