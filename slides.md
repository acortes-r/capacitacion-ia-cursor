---
theme: none
title: Desarrollo con IA usando Cursor
colorSchema: light
fonts:
  provider: none
layout: cover
transition: none
---

# Desarrollo con IA usando Cursor

De programar a mano a trabajar con un agente

<!--
**2 min**

**Di:** Hoy vemos cómo pasar de escribir todo a mano a trabajar con un agente. El agente escribe rápido, pero ustedes siguen decidiendo qué se hace y si está bien.

**Pregunta al grupo:** ¿quién ya usó IA para programar? ¿Cómo le fue?
-->

---
layout: agenda
---

# Lo que vamos a ver

<div class="cols">
<div>

1. Por qué cambiar
2. Cursor
3. Inicializar un proyecto
4. Reglas y permisos
5. MCP
6. Skills

</div>
<div>

7. OpenSpec
8. TDD con agentes
9. GitHub, PRs y reviewers
10. CI/CD
11. Varios agentes con Herdr
12. Primeros pasos

</div>
</div>

<!--
**2 min**

**Di:** Primero preparamos el proyecto, temas 1 al 6. Después recorremos el flujo completo, del 7 al 12.

**Detalle:** son unos 125 minutos sin contar preguntas. Haz la pausa después de "Regla, skill o MCP".

**Sigue:** veamos primero qué cambia en el día a día.
-->

---

# Tu trabajo cambia de lugar

Escribes menos código. Piensas y revisas más.

<div class="cols">
<div>

### Antes

- Entender
- **Escribir**
- Probar

</div>
<div>

### Con un agente

- **Definir** qué quieres
- El agente escribe
- **Verificar** el resultado

</div>
</div>

<!--
**3 min**

**Di:** Antes, la mayor parte del tiempo se iba en escribir. Ahora se va en definir bien y en revisar.

**Detalle:** saber programar sigue siendo necesario. Sin eso no puedes revisar lo que entrega el agente.

**Pregunta al grupo:** ¿qué parte de su semana es más repetitiva?
-->

---

# Dónde ayuda y dónde falla

<div class="cols">
<div>

### Ayuda mucho

- Explicar código ajeno
- Tareas repetitivas
- Tests y documentación

</div>
<div>

### Hay que vigilarlo

- Inventa cosas con seguridad
- No conoce tu negocio
- Hace más de lo que pediste

</div>
</div>

<!--
**3 min**

**Di:** Es como alguien muy rápido que acaba de entrar al equipo. Sabe mucho de código y nada de su negocio.

**Ejemplo:** puede usar una función que no existe y sonar totalmente convencido.

**Sigue:** mucho de esto mejora según cómo le pides las cosas.
-->

---

# El contexto hace la diferencia

<div class="cols">
<div>

### Pedido suelto

> Agrega login

El agente adivina todo lo demás.

</div>
<div>

### Pedido claro

> Agrega login con correo. Usa el servicio de sesiones que ya existe. Bloquea tras 5 intentos. Primero dame el plan.

El agente sabe qué hacer y cuándo parar.

</div>
</div>

<!--
**3 min**

**Di:** Los dos pedidos buscan lo mismo. Con el primero, el agente rellena los huecos por su cuenta.

**Detalle:** un buen pedido dice qué quiero, qué límites hay y cómo sé que quedó listo.

**Sigue:** ahora veamos la herramienta donde vamos a pedirlo.
-->

---

# Cursor

Un editor de código con un agente integrado.

<div class="cols">
<div>

- **Ask:** pregunta, no cambia nada
- **Plan:** propone antes de tocar código
- **Agent:** hace los cambios

Empieza en Plan. Pasa a Agent cuando el plan te convenza.

</div>
<MockCursor />
</div>

<!--
**4 min**

**Di:** Es un editor como los que ya conocen, con un agente adentro. Lo importante es elegir el modo.

**Detalle:** Ask para conocer un repo, Plan para casi cualquier cambio, Agent para ejecutar.

**En vivo:** abre Cursor y muestra dónde se cambia de modo. El dibujo es una versión simplificada.
-->

---

# Cursor en la terminal

El mismo tipo de agente, sin abrir el editor.

| Usa la app para… | Usa el CLI para… |
|---|---|
| Ver y revisar cambios | Trabajar desde la terminal |
| Editar junto al agente | Correr varios agentes a la vez |
| Empezar a aprender | Automatizar con scripts |

<!--
**2 min**

**Di:** También se puede usar desde la terminal. Si van empezando, usen la app: es más fácil ver los cambios.

**Antes de presentar:** confirma el comando de instalación del CLI. Los docs de Cursor redirigen hoy a docs.grok.com, donde el comando es `grok`.
-->

---

# Modelo, contexto y costo

- **Modelo:** uno rápido para lo simple, uno potente para planear
- **Contexto:** lo que el agente puede ver en la conversación
- **Costo:** más contexto y más potencia cuestan más

**Una tarea, una conversación.** Al terminar, abre otra.

<!--
**3 min**

**Di:** El contexto es la memoria de trabajo de la conversación. Si mezclas tres temas, el agente se confunde.

**Consejo:** al cambiar de tarea, abre una conversación nueva.

**Si preguntan por precios:** cambian seguido, así que hay que revisar el plan contratado.
-->

---

# Inicializar un proyecto

Darle al agente lo que necesita saber antes de empezar.

<Flow :steps="[
  { title: 'Entender', text: 'Objetivo y estado actual' },
  { title: 'OpenSpec', text: 'Carpeta de specs' },
  { title: 'AGENTS.md', text: 'Cómo se trabaja aquí' },
  { title: 'Tests y CI', text: 'Red de seguridad' },
  { title: 'Primer cambio', text: 'Pequeño y completo' }
]" />

Los pasos son los mismos para un proyecto nuevo y uno existente. Cambia el punto de partida.

<!--
**3 min**

**Di:** Sin preparación, cada persona le explica lo mismo al agente todos los días. Aquí lo dejamos escrito una vez.

**Detalle:** todo se guarda en Git, así que lo comparte el equipo entero.

**Sigue:** veamos primero el caso de un proyecto nuevo.
-->

---

# Proyecto nuevo

Tú decides las reglas desde el inicio.

1. Define objetivo, stack y arquitectura
2. Corre `openspec init --tools cursor`
3. Escribe las convenciones en `AGENTS.md`
4. Agrega tests, lint y CI desde el primer commit
5. Haz un feature mínimo de punta a punta

<!--
**3 min**

**Di:** Es el caso más fácil, porque no hay historia que respetar.

**Detalle:** el primer feature sirve de ejemplo. El agente copiará su estilo, así que revísenlo con más cuidado.

**Sigue:** lo más común, en cambio, es llegar a un proyecto que ya existe.
-->

---

# Proyecto existente

Primero entiende. Después cambia.

1. Pide al agente que explore y explique el repo
2. Corre `openspec init --tools cursor` en la raíz
3. Saca las convenciones del código y corrígelas a mano
4. Comprueba que los tests corren
5. Empieza con un cambio pequeño y de bajo riesgo

**No documentes todo.** Las specs crecen con cada cambio.

<!--
**4 min**

**Di:** Aquí el orden importa: primero entender, después cambiar.

**Ejemplo para el paso 1, en modo Ask:** "Explica la arquitectura, cómo se corre y cómo se prueba. Cita los archivos".

**Cuidado en el paso 3:** el agente puede tomar código viejo como si fuera la convención. Alguien del equipo debe corregirlo.

**Si preguntan qué hacer sin tests:** cubrir solo la parte que se va a tocar.
-->

---
class: dense
---

# Qué crea OpenSpec

<div class="cols">
<div>

```txt
mi-proyecto/
├── AGENTS.md        ← lo escribes tú
├── openspec/
│   ├── config.yaml  ← contexto
│   ├── specs/       ← cómo funciona hoy
│   └── changes/     ← qué va a cambiar
└── .cursor/
    ├── commands/
    └── skills/
```

</div>
<div>

- **specs:** lo que el sistema ya hace
- **changes:** los cambios en curso
- **config.yaml:** stack y convenciones para las propuestas

</div>
</div>

<!--
**3 min**

**Di:** Fíjense en dos carpetas. `specs` dice cómo funciona hoy el sistema. `changes` dice qué estamos por cambiar.

**Detalle:** `openspec init` crea la configuración, los comandos y las skills. Las otras carpetas se llenan con el uso. `AGENTS.md` lo escriben ustedes.

**Consejo:** reinicien Cursor después de correrlo para que aparezcan los comandos.
-->

---
class: dense
---

# AGENTS.md

El manual de bienvenida para el agente.

```md
# Proyecto: Agenda

## Comandos
- Correr: `npm run dev`
- Probar: `npm test`

## Convenciones
- TypeScript estricto
- La lógica va en `src/services`, no en las rutas
- Todo cambio lleva test
```

Corto y concreto. Si el agente repite un error, agrega una línea.

<!--
**3 min**

**Di:** Imaginen que alguien entra hoy al equipo. ¿Qué le dirían en los primeros diez minutos? Eso va aquí.

**Evita:** frases como "escribe buen código". No le dicen nada concreto al agente.

**Detalle:** "Agenda" es un proyecto ficticio.
-->

---

# Reglas

Instrucciones que Cursor aplica solo.

```md
---
description: Reglas para la API
globs: src/api/**/*.ts
alwaysApply: false
---

- Valida la entrada antes de usarla
- Nunca regreses errores internos al cliente
```

`AGENTS.md` es general. Una regla puede aplicar **solo a ciertos archivos**.

<!--
**3 min**

**Di:** `AGENTS.md` es para todo el proyecto. Una regla puede aplicar solo a una parte, como la API.

**Detalle:** van en `.cursor/rules` con extensión `.mdc`. Un `.md` normal en esa carpeta se ignora.

**Consejo:** usen poco `alwaysApply: true`, porque ocupa contexto en cada conversación.

**Sigue:** pero una regla se puede olvidar. Para lo peligroso hace falta un límite.
-->

---

# Permisos

Una regla es una instrucción. Un permiso es un límite real.

| Nivel | Qué pasa | Ejemplos |
|---|---|---|
| <span class="allow">Allow</span> | Lo hace solo | commit, tests, lint |
| <span class="ask">Ask</span> | Te pregunta | push, crear PR, instalar paquetes |
| <span class="deny">Deny</span> | No puede | force push, rebase, `reset --hard`, leer `.env` |

¿Se deshace fácil? **Allow.** ¿Lo ven otros? **Ask.** ¿Puede borrar trabajo? **Deny.**

<!--
**4 min**

**Di:** La pregunta clave es qué tan fácil se deshace. Un commit es local. Un push ya lo ve el equipo. Un force push puede borrar trabajo de otra persona.

**Pregunta al grupo:** ¿en qué nivel pondrían borrar una rama?

**Sigue:** veamos cómo se configura.
-->

---
class: dense
---

# Cómo se configura

Un hook revisa el comando antes de que corra.

```json
{
  "version": 1,
  "hooks": {
    "beforeShellExecution": [{
      "command": ".cursor/hooks/git-guard.sh",
      "matcher": "git push|git rebase|git reset|gh pr create",
      "failClosed": true
    }]
  }
}
```

Va en `.cursor/hooks.json` y se comparte por Git.

<!--
**3 min**

**Di:** Un hook es un script que revisa el comando antes de que corra. No hace falta memorizar esto, solo saber que existe.

**Detalle:** con `failClosed`, si el script falla, el comando se bloquea. Los commits y tests van en la lista de permitidos de Cursor.

**Antes de presentar:** prueba el hook en la versión de Cursor que usará el equipo.
-->

---

# El script del hook

```bash
#!/bin/bash
cmd=$(jq -r '.command // empty')

case "$cmd" in
  *push*--force*|*push*" -f"*|*"git rebase"*|*"reset --hard"*)
    echo '{ "permission": "deny" }' ;;
  *)
    echo '{ "permission": "ask" }' ;;
esac
```

Es una ayuda, no una garantía. **Protege también `main` en GitHub.**

<!--
**3 min**

**Di:** Si ve force push, rebase o reset, lo bloquea. Con un push normal o un PR, pregunta.

**Detalle:** un filtro de texto no cubre todas las formas de escribir un comando. Por eso también protegemos `main` en GitHub.

**Para que funcione:** instalar `jq` y dar permiso con `chmod +x`. Leer `.env` se controla con otro hook, `beforeReadFile`.
-->

---

# Lo que nunca se comparte

- Contraseñas, tokens y llaves
- Datos reales de clientes
- Accesos a producción

Para probar, usa **datos inventados**.

<!--
**3 min**

**Di:** Lo que entra al chat se envía a un servicio externo. Trátenlo como si lo mandaran por correo fuera de la empresa.

**Si preguntan qué hacer si se filtra un token:** primero se revoca, después se investiga.

**Consejo:** revisen juntos el modo de privacidad de Cursor y la política de la empresa.
-->

---

# MCP

Conecta al agente con tus herramientas.

<Flow :steps="[
  { title: 'Agente', text: '“Lee el ticket ABC-12”' },
  { title: 'Servidor MCP', text: 'Traduce el pedido' },
  { title: 'Herramienta', text: 'Linear, Figma, Sentry…' }
]" />

- Lee un ticket sin copiar y pegar
- Consulta un error de producción
- Revisa un diseño

<!--
**3 min**

**Di:** Es un conector común entre el agente y las herramientas que ya usan. En vez de copiar y pegar un ticket, el agente lo lee.

**Detalle:** MCP significa Model Context Protocol. Es un estándar abierto, así que un mismo servidor sirve para distintos agentes.
-->

---

# Configurar un MCP

```json
{
  "mcpServers": {
    "linear": {
      "url": "https://mcp.linear.app/mcp"
    }
  }
}
```

- Para el proyecto: `.cursor/mcp.json`
- Solo para ti: `~/.cursor/mcp.json`

<!--
**2 min**

**Di:** Son unas pocas líneas. Si va en el proyecto, lo comparte el equipo. Si va en tu carpeta personal, solo lo tienes tú.

**Detalle:** Linear es un ejemplo. Al conectarlo, pide iniciar sesión en el navegador.
-->

---

# MCP con cuidado

- Instala solo servidores confiables
- Da los permisos mínimos, de preferencia lectura
- No guardes tokens en el repo
- Conecta pocos: cada uno ocupa contexto

¿Ya existe un buen CLI? Úsalo. Para GitHub, `gh` suele bastar.

<!--
**3 min**

**Di:** Cada conexión le da más alcance al agente, y también más formas de equivocarse.

**Ejemplo:** un ticket o una página pueden traer instrucciones escondidas para el agente. Se llama prompt injection.

**Consejo:** pidan confirmación para todo lo que escriba en otro sistema.
-->

---

# Skills

Una receta que el agente sigue para una tarea.

```md
---
name: crear-endpoint
description: Úsala al agregar un endpoint nuevo a la API
---

1. Escribe el test del endpoint
2. Crea la ruta y su validación
3. Pon la lógica en `src/services`
4. Corre `npm test`
```

Va en `.cursor/skills/crear-endpoint/SKILL.md`.

<!--
**3 min**

**Di:** Es una receta. Si ya explicaste el mismo proceso tres veces, conviértelo en skill.

**Detalle:** la descripción es lo más importante, porque con ella el agente decide cuándo usarla.

**Cuidado:** lean las skills de terceros antes de instalarlas, porque pueden incluir scripts.
-->

---

# Regla, skill o MCP

| | Responde a | Ejemplo |
|---|---|---|
| **Regla** | ¿Cómo trabajamos? | “Todo cambio lleva test” |
| **Skill** | ¿Cómo se hace esta tarea? | “Crear un endpoint” |
| **MCP** | ¿A qué me conecto? | “Leer tickets de Linear” |
| **Permiso** | ¿Qué puedo hacer? | “Pregunta antes de un push” |

<!--
**3 min**

**Di:** Este es el resumen de lo visto hasta aquí. Si se confunden, regresen a la pregunta de la segunda columna.

**Pregunta al grupo:** "Usamos commits pequeños", ¿es regla, skill o MCP? Respuesta: regla.

**Pausa:** buen momento para preguntas y 10 minutos de descanso.
-->

---

# Primero el plan, luego el código

Corregir un plan toma minutos. Corregir código equivocado toma horas.

<Flow :steps="[
  { title: 'Plan', text: 'Acordar qué se hará' },
  { title: 'Work', text: 'Hacerlo por partes' },
  { title: 'Verify', text: 'Comprobar que cumple' }
]" loop="Si algo no cumple, se corrige" />

<!--
**3 min**

**Di:** Si solo se llevan una idea de hoy, que sea esta. Las herramientas van a cambiar; el orden no.

**Detalle:** el agente programa tan rápido que un malentendido se vuelve mucho código equivocado en minutos.

**Sigue:** OpenSpec nos ayuda a seguir ese orden.
-->

---

# OpenSpec

El acuerdo queda escrito en el repo, no perdido en un chat.

<Flow :steps="[
  { title: 'Explore', text: 'Aclarar la idea', code: '/opsx-explore' },
  { title: 'Propose', text: 'Escribir el plan', code: '/opsx-propose' },
  { title: 'Apply', text: 'Programar', code: '/opsx-apply' },
  { title: 'Verify', text: 'Comparar', code: '/opsx-verify' },
  { title: 'Archive', text: 'Guardar', code: '/opsx-archive' }
]" />

Tú apruebas entre un paso y otro.

<!--
**4 min**

**Di:** Son cinco pasos, y ustedes aprueban entre uno y otro. Explore es opcional: sirve cuando la idea aún no está clara.

**Detalle:** Verify no viene activado. Se activa con `openspec config profile` y luego `openspec update` en el proyecto.

**Sigue:** veamos el paso más importante, Propose.
-->

---

# Propose: el plan

```txt
/opsx-propose "Bloquear el login tras 5 intentos fallidos"
```

| Archivo | Responde a |
|---|---|
| `proposal.md` | ¿Qué cambia y por qué? |
| `specs/` | ¿Cómo debe comportarse? |
| `design.md` | ¿Cómo lo vamos a construir? |
| `tasks.md` | ¿Cuáles son los pasos? |

**El equipo lo revisa antes de programar.**

<!--
**4 min**

**Di:** Con una frase, el agente prepara cuatro documentos. Todavía no hay código, y ese es el punto.

**Al revisar, busquen:** casos que faltan, cosas que nadie pidió y supuestos falsos.

**Ejemplo:** ¿qué pasa si la persona olvida su contraseña mientras la cuenta está bloqueada?
-->

---

# Una spec se lee fácil

```md
### Requirement: Bloqueo por intentos fallidos
The system SHALL lock the account after 5 failed attempts.

#### Scenario: Quinto intento fallido
- **WHEN** la persona falla por quinta vez
- **THEN** la cuenta se bloquea 15 minutos
```

Cada escenario puede convertirse en un test.

<!--
**3 min**

**Di:** Lean el escenario en voz alta: cuando pasa esto, entonces pasa aquello. No es código, así que también lo puede revisar alguien de producto.

**Detalle:** Requirement, SHALL, Scenario, WHEN y THEN son parte del formato. El resto puede ir en español.
-->

---

# Apply, Verify y Archive

- **Apply:** el agente avanza tarea por tarea y las marca
- **Verify:** compara el código con la spec
- **Archive:** la spec del cambio pasa a ser la del sistema

Verify no reemplaza tu revisión. **Prueba el cambio tú también.**

<!--
**3 min**

**Di:** Apply hace el trabajo, Verify lo compara y Archive lo guarda como la nueva verdad del sistema.

**Detalle:** si durante Apply aparece algo nuevo, primero se corrige el plan y después el código.

**Consejo:** Archive hace que la documentación crezca sola con cada cambio.
-->

---

# ¿Siempre necesito OpenSpec?

| Cambio | Qué hacer |
|---|---|
| Corregir un texto | Directo |
| Arreglar un bug claro | Un test y el arreglo |
| Feature o cambio de comportamiento | **OpenSpec** |
| Algo que toca varias partes | **OpenSpec** |

<!--
**2 min**

**Di:** No. Si lo usan para corregir una coma, lo van a abandonar en una semana.

**Regla práctica:** si el cambio se explica en una frase y nadie puede entenderlo mal, háganlo directo.
-->

---

# Un flujo parecido: CE

Compound Engineering sigue la misma idea con otros nombres.

<Flow :steps="[
  { title: 'Brainstorm', text: 'Aclarar la idea' },
  { title: 'Plan', text: 'Escribir el plan' },
  { title: 'Work', text: 'Programar y revisar' },
  { title: 'Compound', text: 'Guardar lo aprendido' }
]" loop="Cada ciclo ayuda al siguiente" />

Nosotros usaremos **OpenSpec**.

<!--
**2 min**

**Di:** Es solo para que lo reconozcan si lo ven. La idea es la misma: aclarar, planear, hacer y aprender.

**Detalle:** vale la pena copiar Compound. Si algo costó resolver, déjenlo escrito para la próxima.

**Evita:** entrar en detalles. No conviene aprender dos flujos a la vez.
-->

---

# TDD: primero el test

El test le dice al agente qué significa “terminado”.

<Flow :steps="[
  { title: 'Red', text: 'Escribe un test que falla' },
  { title: 'Green', text: 'Haz que pase con lo mínimo' },
  { title: 'Refactor', text: 'Mejora sin romperlo' }
]" loop="Repite con el siguiente caso" />

Sin tests, el agente solo puede **suponer** que funciona.

<!--
**4 min**

**Di:** El test es la definición de "terminado". Sin él, el agente dice que funciona porque cree que funciona.

**Detalle:** hay que ver el test fallar primero. Si pasa desde el inicio, no está probando lo nuevo.

**Si dicen que TDD es lento:** el agente escribe buena parte de los tests, así que cuesta menos que antes.
-->

---

# La trampa más común

El test falla y el agente cambia el test.

```diff
- expect(cuenta.bloqueada).toBe(true)
+ expect(cuenta.bloqueada).toBe(false)
```

- Revisa **primero los tests**, luego el código
- Pide que explique cualquier cambio a un test existente
- Agrega la regla: “No cambies un test para que pase”

<!--
**3 min**

**Di:** Miren el cambio. El test decía que la cuenta se bloquea, y ahora dice que no. Todo sale en verde y el bug sigue ahí.

**Detalle:** a veces sí hay que cambiar el test, porque cambió el requisito. Esa decisión la toma una persona.
-->

---

# Todo cambio pasa por un PR

<Flow :steps="[
  { title: 'Rama', text: 'Una por cambio' },
  { title: 'Commits', text: 'Pequeños y claros' },
  { title: 'PR', text: 'Qué cambia y por qué' },
  { title: 'Revisión', text: 'CI, bot y persona' },
  { title: 'Merge', text: 'A main' }
]" />

**PRs pequeños.** Si no se puede revisar con calma, se divide.

<!--
**3 min**

**Di:** El agente produce mucho código, y ahora lo que tarda es revisar. Por eso el tamaño del PR importa más que antes.

**Detalle:** un commit atómico tiene un solo cambio lógico, fácil de entender y de revertir.
-->

---

# GitHub desde la terminal

`gh` permite que tú y el agente usen GitHub sin salir de la terminal.

```bash
gh issue view 42      # leer el issue
gh pr create --draft  # abrir un PR en borrador
gh pr checks          # ver si pasó el CI
gh pr view --comments # leer comentarios
```

También puedes pedirlo: “Revisa por qué falló el CI de este PR”.

<!--
**3 min**

**Di:** `gh` es GitHub en la terminal. Lo útil es que el agente también lo puede usar.

**Para instalarlo en Mac:** `brew install gh` y luego `gh auth login`.

**Cuidado:** el agente usa tu sesión, así que actúa con tus permisos y a tu nombre.
-->

---

# CodeRabbit: la primera revisión

Un bot que comenta el PR en minutos.

<div class="cols">
<div>

- Encuentra bugs y descuidos
- También se equivoca
- Evalúa cada comentario: ¿aplica o no?
- Si no aplica, responde por qué

</div>
<MockReview />
</div>

<!--
**3 min**

**Di:** Encuentra descuidos antes de que otra persona gaste tiempo en ellos. Pero opina, no manda.

**Evita:** pedirle al agente "aplica todos los comentarios". Pídele que juzgue cada uno y explique por qué.
-->

---

# La última palabra es humana

| Quién | Qué revisa |
|---|---|
| **CI** | Que compile y pasen los tests |
| **Bot** | Bugs y descuidos |
| **Persona** | Que sea lo correcto para el negocio |

Si abres el PR, **respondes por ese código**, lo haya escrito quien lo haya escrito.

<!--
**3 min**

**Di:** "Lo hizo la IA" no es una respuesta en una revisión. Si no puedes explicar el cambio, todavía no abras el PR.

**Detalle:** el CI y el bot no saben si el cambio tiene sentido para el negocio. Eso lo sabe una persona.
-->

---

# CI/CD

Revisiones y entregas automáticas.

<Flow :steps="[
  { title: 'Push', text: 'Subes tu rama' },
  { title: 'CI', text: 'Lint, tests y build' },
  { title: 'Merge', text: 'Solo si todo pasa' },
  { title: 'Deploy', text: 'Automático' },
  { title: 'Monitoreo', text: 'Si falla, rollback' }
]" />

- **CI** revisa cada cambio
- **CD** lo entrega

<!--
**3 min**

**Di:** CI revisa cada cambio en automático. CD lo lleva a producción.

**Detalle:** rollback es volver a la versión anterior. Hay que saber hacerlo antes de necesitarlo.

**Pregunta al grupo:** ¿cuánto tardarían hoy en regresar a la versión anterior?
-->

---
class: dense
---

# Un CI básico

<div class="cols">
<div>

```yaml
name: CI
on: pull_request
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

</div>
<MockChecks />
</div>

En GitHub, marca este check como **obligatorio** para `main`.

<!--
**3 min**

**Di:** Con esto basta para empezar: lint, tests y build en cada PR. En el dibujo falló un test, así que el build ya no corrió.

**Detalle:** va en `.github/workflows/ci.yml`. El ejemplo es para Node, hay que adaptarlo a su stack.

**Importante:** si el check no es obligatorio en GitHub, el merge no se bloquea.
-->

---

# Herdr: varios agentes a la vez

<div class="cols">
<div>

- Ves qué agente trabaja y cuál te espera
- **Terminal:** se abre con `herdr`
- **App:** para escritorio
- Un worktree por agente, para que no choquen

Primero domina **un** agente.

</div>
<MockHerdr />
</div>

<!--
**3 min**

**Di:** Cuando ya dominen un agente, pueden tener varios. Herdr muestra quién trabaja y quién los está esperando.

**Detalle:** un worktree es otra carpeta del mismo repo con su propia rama. Así dos agentes no editan los mismos archivos.

**Si preguntan:** la app y la versión de terminal son programas separados y no comparten agentes.
-->

---

# Errores comunes al empezar

- Pedir demasiado en un solo mensaje
- Aceptar código sin leerlo
- Insistir en una conversación que ya se perdió
- Instalar muchas herramientas el primer día

<!--
**3 min**

**Di:** Todos pasamos por estos cuatro. El más caro es aceptar código sin leerlo.

**Consejo:** si el agente falla dos veces en lo mismo, abran una conversación nueva y expliquen mejor el problema.
-->

---

# Primeros pasos

| Cuándo | Qué |
|---|---|
| **Semana 1** | Un proyecto piloto con `AGENTS.md` y permisos |
| **Semana 2** | Un cambio pequeño con OpenSpec |
| **Semana 3** | CodeRabbit y CI en todos los PRs |
| **Semana 4** | Revisar qué funcionó y ajustar |

Mide dos cosas: **tiempo por cambio** y **bugs**.

<!--
**4 min**

**Di:** No cambien todo el lunes. Un proyecto, un paso por semana.

**Antes de empezar:** anoten cuánto tardan hoy en un cambio y cuántos bugs salen, para poder comparar.

**Acuerden aquí mismo:** cuál será el proyecto piloto y quién cuidará las reglas compartidas.
-->

---
layout: cover
---

# Tú decides. El agente ejecuta. Los dos verifican.

¿Preguntas?

<!--
**3 min**

**Di:** Recuerden el orden: plan, work, verify. Lo demás son herramientas para seguirlo.

**Si nadie pregunta:** ¿qué es lo primero que probarían esta semana?
-->
