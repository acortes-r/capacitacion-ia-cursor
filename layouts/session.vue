<template>
  <div class="slidev-layout deck-session"><slot /></div>
</template>

<style>
.slidev-layout.deck-session { background: var(--blue); color: #fff; }
.slidev-layout.deck-session h1 { font-size: 50px; margin-bottom: 26px; }
.slidev-layout.deck-session li { font-size: 25px; margin: 11px 0; }
.slidev-layout.deck-session li::marker { color: #c5d0ff; }
</style>
