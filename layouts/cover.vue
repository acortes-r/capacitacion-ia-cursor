<template>
  <div class="slidev-layout deck-cover"><slot /></div>
</template>

<style>
.slidev-layout.deck-cover { background: var(--ink); color: #fff; display: flex; flex-direction: column; justify-content: center; }
.slidev-layout.deck-cover h1 { font-size: 66px; max-width: 760px; }
.slidev-layout.deck-cover p { font-size: 25px; color: #c3cde6; }
</style>
