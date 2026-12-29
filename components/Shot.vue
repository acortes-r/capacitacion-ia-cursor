<script setup lang="ts">
import { ref } from 'vue'

// Shows public/<file>, or a labelled placeholder until that file exists.
const props = defineProps<{ file: string; alt: string }>()
const missing = ref(false)
const src = import.meta.env.BASE_URL + props.file
</script>

<template>
  <div v-if="missing" class="shot empty">
    <strong>Captura pendiente</strong>
    <span>{{ alt }}</span>
    <code>public/{{ file }}</code>
  </div>
  <img v-else class="shot" :src="src" :alt="alt" @error="missing = true">
</template>

<style scoped>
.shot { width: 100%; height: 320px; border-radius: 8px; object-fit: contain; }
.empty { border: 2px dashed #9aa6bd; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 10px; text-align: center; padding: 20px; font-size: 18px; color: var(--muted); }
</style>
