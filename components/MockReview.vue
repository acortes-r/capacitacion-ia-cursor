<template>
  <div class="mock" role="img" aria-label="Comentario de un bot en una línea de código y respuesta del autor del PR">
    <div class="mock-head mock-mono">src/services/citas.ts</div>
    <div class="line mock-mono"><span>12</span>const cita = citas.find(porId)</div>
    <div class="line added mock-mono"><span>13</span>return cita.fecha</div>
    <div class="mock-body">
      <div class="note">
        <strong>CodeRabbit</strong>
        <div>Si no hay cita, <code>cita</code> es undefined y esto falla.</div>
      </div>
      <div class="note reply">
        <strong>Autor del PR</strong>
        <div>Aplica. Agregué el caso y su test.</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.line { padding: 7px 16px; white-space: pre; }
.line span { color: var(--muted); margin-right: 14px; }
.added { background: #e6f1ea; }
.note { border: 1.5px solid var(--line); border-radius: 8px; padding: 10px 14px; }
.reply { margin: 10px 0 0 26px; background: var(--tint); }
</style>
