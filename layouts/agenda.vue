<template>
  <div class="slidev-layout deck-agenda"><slot /></div>
</template>

<style>
.slidev-layout.deck-agenda { background: var(--soft); color: var(--ink); }
.slidev-layout.deck-agenda h1 { font-size: 50px; margin-bottom: 26px; }
.slidev-layout.deck-agenda li { font-size: 25px; margin: 11px 0; }
.slidev-layout.deck-agenda li::marker { color: var(--accent); }
</style>
