<template>
  <div class="mock" role="img" aria-label="Chat del agente en modo Plan, con un plan de tres pasos por aprobar">
    <div class="mock-head">Agente</div>
    <div class="mock-body">
      <div class="ask-bubble">Agrega recordatorios por correo</div>
      <div class="plan">
        <strong>Plan</strong>
        <ol>
          <li>Test del recordatorio</li>
          <li>Servicio de envío</li>
          <li>Opción en el perfil</li>
        </ol>
      </div>
      <div class="modes">
        <span>Ask</span><span class="on">Plan</span><span>Agent</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.ask-bubble { background: var(--tint); border-radius: 10px; padding: 9px 14px; width: fit-content; margin: 0 0 16px auto; }
.plan ol { margin: 6px 0 18px; padding-left: 22px; }
.plan li { margin: 5px 0; }
.modes { display: flex; gap: 6px; border: 1.5px solid var(--line); border-radius: 8px; padding: 6px; }
.modes span { flex: 1; text-align: center; padding: 6px 0; border-radius: 5px; color: var(--muted); }
.modes .on { background: var(--accent); color: #fff; font-weight: 680; }
</style>
