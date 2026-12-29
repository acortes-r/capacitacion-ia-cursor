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
Bienvenida. Son dos sesiones de 90 minutos.
Idea central: el agente escribe código rápido, pero el equipo sigue decidiendo qué se hace y si está bien hecho.
-->

---
layout: session
---

# Sesión 1: Preparar el terreno

1. Por qué cambiar
2. Cursor
3. Inicializar un proyecto
4. Reglas y permisos
5. MCP
6. Skills

<!--
Tiempos sugeridos: 10, 15, 30, 15, 10 y 10 minutos.
Hoy preparamos el proyecto. En la segunda sesión recorremos el flujo completo.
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
Saber programar sigue siendo necesario: sin eso no se puede revisar lo que entrega el agente.
Preguntar al grupo: ¿qué parte de su semana es más repetitiva?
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
"Inventa con seguridad": puede usar una función que no existe y sonar convencido.
Por eso más adelante hablamos de tests, revisión y CI.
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
Un buen pedido dice tres cosas: qué quiero, qué límites hay y cómo sé que quedó listo.
OpenSpec, que vemos en la sesión 2, ordena justamente esto.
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
<Shot file="cursor-modos.png" alt="Selector de modos en Cursor" />
</div>

<!--
Ask sirve para conocer un repo. Plan para cualquier cambio que no sea trivial. Agent para ejecutar.
Mostrar en vivo dónde se cambia de modo.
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
ANTES DE PRESENTAR: confirmar el comando de instalación y el nombre del CLI.
Los docs de Cursor (cursor.com/docs/cli) redirigen hoy a docs.grok.com, donde el comando es `grok`.
Recomendación para el equipo: empezar con la app.
-->

---

# Modelo, contexto y costo

- **Modelo:** uno rápido para lo simple, uno potente para planear
- **Contexto:** lo que el agente puede ver en la conversación
- **Costo:** más contexto y más potencia cuestan más

**Una tarea, una conversación.** Al terminar, abre otra.

<!--
Las conversaciones muy largas mezclan temas y el agente pierde precisión.
Los precios y modelos cambian seguido: revisar el plan contratado, no memorizar cifras.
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
Sin esta preparación, cada persona le explica lo mismo al agente todos los días.
Todo esto se guarda en Git, así que el equipo entero lo comparte.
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
El primer feature funciona como ejemplo: el agente copiará su estilo en los siguientes.
Por eso vale la pena revisarlo con más cuidado.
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
Paso 1, en modo Ask: "Explica la arquitectura, cómo se corre y cómo se prueba. Cita los archivos".
Paso 3: el agente puede tomar código viejo como si fuera la convención. Alguien del equipo debe corregirlo.
Paso 4: si no hay tests, cubrir solo la parte que se va a tocar.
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
`openspec init --tools cursor` crea config.yaml y los comandos y skills de Cursor.
Las carpetas specs y changes se van llenando con el uso.
Reiniciar Cursor después de correrlo para que aparezcan los comandos.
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
"Agenda" es un proyecto ficticio.
Evitar frases como "escribe buen código": no le dicen nada al agente.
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
Se guardan en .cursor/rules con extensión .mdc. Un archivo .md normal en esa carpeta se ignora.
alwaysApply: true la carga siempre. Usarlo poco: ocupa contexto en cada conversación.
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
Un commit es local y se puede deshacer. Un push ya lo ve el equipo. Un force push puede borrar trabajo ajeno.
El agente puede olvidar una regla escrita; por eso lo peligroso va en permisos.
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
failClosed: si el script falla, el comando se bloquea.
Los commits y tests no pasan por el hook: se agregan a la lista de permitidos de Cursor.
El CLI además tiene listas allow y deny en .cursor/cli.json, sin lista ask.
Probarlo en la versión de Cursor del equipo antes de confiar en él.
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
Un filtro de texto no cubre todas las formas de escribir un comando. La protección de ramas en GitHub es la segunda barrera.
Necesita jq instalado y permiso de ejecución: chmod +x .cursor/hooks/git-guard.sh
La lectura de .env se controla aparte, con el hook beforeReadFile.
-->

---

# Lo que nunca se comparte

- Contraseñas, tokens y llaves
- Datos reales de clientes
- Accesos a producción

Para probar, usa **datos inventados**.

<!--
Lo que entra al chat se envía a un servicio externo.
Revisar el modo de privacidad de Cursor y la política de la empresa.
Si un token se filtra: revocarlo primero, investigar después.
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
MCP significa Model Context Protocol. Es un estándar abierto: el mismo servidor sirve para distintos agentes.
Analogía: un conector común entre el agente y las herramientas.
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
Linear es solo un ejemplo; cambiarlo por la herramienta que use el equipo.
Al conectarlo, pide iniciar sesión en el navegador.
-->

---

# MCP con cuidado

- Instala solo servidores confiables
- Da los permisos mínimos, de preferencia lectura
- No guardes tokens en el repo
- Conecta pocos: cada uno ocupa contexto

¿Ya existe un buen CLI? Úsalo. Para GitHub, `gh` suele bastar.

<!--
Un ticket o una página externa puede traer instrucciones maliciosas para el agente (prompt injection).
Por eso conviene pedir confirmación para cualquier acción que escriba.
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
La descripción es lo más importante: con ella el agente decide cuándo usar la skill.
Buena señal para crear una: ya explicaste el mismo proceso tres veces.
Leer las skills de terceros antes de instalarlas: pueden incluir scripts.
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
Este es el resumen de la sesión 1. Buen momento para preguntas.
-->

---
layout: session
---

# Sesión 2: El flujo completo

7. OpenSpec
8. TDD con agentes
9. GitHub, PRs y reviewers
10. CI/CD
11. Varios agentes con Herdr
12. Primeros pasos

<!--
Tiempos sugeridos: 35, 15, 20, 10, 5 y 5 minutos.
Repaso rápido: ya tenemos contexto, reglas, permisos, MCP y skills.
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
Esta es la idea más importante de la capacitación. Las herramientas pueden cambiar; el orden no.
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
Explore es opcional: sirve cuando la idea todavía no está clara.
Verify no viene en el perfil inicial. Activarlo con `openspec config profile` y luego `openspec update` en el proyecto.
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
Qué buscar al revisar: casos que faltan, alcance de más y supuestos falsos.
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
Las palabras Requirement, SHALL, Scenario, WHEN y THEN son parte del formato de OpenSpec. El resto puede ir en español.
También la puede revisar alguien de producto, porque no es código.
-->

---

# Apply, Verify y Archive

- **Apply:** el agente avanza tarea por tarea y las marca
- **Verify:** compara el código con la spec
- **Archive:** la spec del cambio pasa a ser la del sistema

Verify no reemplaza tu revisión. **Prueba el cambio tú también.**

<!--
Si durante Apply aparece algo nuevo, primero se actualiza el plan y después el código.
Archive es lo que hace que la documentación crezca sola con cada cambio.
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
Usarlo para todo cansa al equipo y hace que lo abandonen.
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
Solo mención, dos minutos. No conviene aprender dos flujos a la vez.
La idea que vale la pena copiar es Compound: si algo costó resolver, dejarlo escrito para la próxima.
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
TDD: Test-Driven Development.
Es importante ver el test fallar primero. Si pasa desde el inicio, no está probando lo nuevo.
Con agentes cuesta menos que antes, porque el agente escribe buena parte de los tests.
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
A veces el cambio al test es correcto porque cambió el requisito. Lo importante es que sea una decisión de una persona.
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
El agente produce código muy rápido. El cuello de botella pasa a ser la revisión, así que el tamaño importa más que antes.
Commit atómico: un solo cambio lógico, fácil de entender y de revertir.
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
Instalación en Mac: brew install gh. Luego: gh auth login.
El agente usa tu sesión, así que actúa con tus permisos y a tu nombre.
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
<Shot file="coderabbit-comentario.png" alt="Comentario de CodeRabbit en un PR" />
</div>

<!--
No pedirle al agente "aplica todos los comentarios". Pedirle que juzgue cada uno y explique.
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
"Lo hizo la IA" no es una explicación válida en una revisión.
Regla práctica: no abrir un PR que no puedas explicar.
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
CI: Continuous Integration. CD: Continuous Delivery o Deployment.
Con más código por día, las revisiones manuales no alcanzan.
Rollback: volver a la versión anterior. Hay que saber hacerlo antes de necesitarlo.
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
```

</div>
<Shot file="pr-checks.png" alt="Checks de un PR en GitHub" />
</div>

En GitHub, marca estos checks como **obligatorios** para `main`.

<!--
Va en .github/workflows/ci.yml. El ejemplo es para Node; adaptarlo al stack del equipo.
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
<Shot file="herdr.png" alt="Herdr con varios agentes" />
</div>

<!--
Demo corta.
La app y la versión de terminal son programas separados y no comparten agentes.
Worktree: otra carpeta del mismo repo con su propia rama. Se crea con git worktree add.
La versión de terminal reconoce al CLI de Cursor.
-->

---

# Errores comunes al empezar

- Pedir demasiado en un solo mensaje
- Aceptar código sin leerlo
- Insistir en una conversación que ya se perdió
- Instalar muchas herramientas el primer día

<!--
Si el agente falla dos veces en lo mismo: parar, abrir una conversación nueva y explicar mejor el problema.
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
Anotar cómo están hoy esas dos medidas, para poder comparar.
Conviene nombrar a una persona responsable de las reglas compartidas.
-->

---
layout: cover
---

# Tú decides. El agente ejecuta. Los dos verifican.

¿Preguntas?

<!--
Recordar el orden: plan, work, verify.
-->
