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
Vamos a ver cómo pasar de escribir todo el código a mano a trabajar con un agente de IA. Un agente es un asistente que lee el proyecto, escribe código y corre comandos. Nosotros seguimos decidiendo qué se hace y si quedó bien.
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
Son 12 temas en orden. Del 1 al 6 preparamos el terreno: la herramienta, el proyecto, las reglas y las conexiones. Del 7 al 12 vemos el flujo de trabajo completo, desde el plan hasta producción.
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
Antes, la mayor parte del tiempo se iba en escribir código. Con un agente, esa parte la hace él, y nuestro tiempo se va en definir bien lo que queremos y en verificar el resultado. Saber programar sigue siendo necesario, porque sin eso no podemos revisar lo que entrega.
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
Ayuda mucho a entender código que no escribimos, a hacer tareas repetitivas y a crear tests y documentación. Pero puede inventar una función que no existe y sonar muy seguro, no conoce las reglas del negocio y a veces cambia cosas que nadie le pidió. Por eso siempre se revisa.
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
Los dos ejemplos piden un login. En el primero, el agente tiene que adivinar cómo hacerlo. En el segundo le decimos qué usar, qué límite poner y que primero nos muestre el plan. Mientras más claro el pedido, menos hay que corregir después.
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
Cursor es un editor de código con un agente adentro. Ask sirve para preguntar sin cambiar nada. Plan propone los pasos antes de tocar código. Agent hace los cambios. Lo recomendable es empezar en Plan y pasar a Agent cuando el plan nos convenza.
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
El agente también se puede usar desde la terminal, sin abrir el editor. La app es mejor para empezar, porque se ven los cambios con claridad. El CLI es útil para quien ya trabaja en terminal, para correr varios agentes o para automatizar tareas.
-->

---

# Modelo, contexto y costo

- **Modelo:** uno rápido para lo simple, uno potente para planear
- **Contexto:** lo que el agente puede ver en la conversación
- **Costo:** más contexto y más potencia cuestan más

**Una tarea, una conversación.** Al terminar, abre otra.

<!--
El modelo es el "cerebro" que usa el agente: hay rápidos para lo simple y potentes para planear. El contexto es todo lo que el agente tiene a la vista en la conversación. Si mezclamos muchos temas, se confunde y cuesta más. Por eso conviene abrir una conversación nueva para cada tarea.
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
Inicializar es dejar escrito lo que el agente necesita saber, para no explicárselo cada vez. Primero entendemos el objetivo, luego instalamos OpenSpec, escribimos el AGENTS.md, aseguramos tests y CI, y hacemos un primer cambio pequeño. Todo queda en Git y lo comparte el equipo.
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
En un proyecto nuevo nosotros ponemos las reglas. Definimos el objetivo y las tecnologías, corremos el comando de OpenSpec, escribimos las convenciones y agregamos tests y CI desde el primer commit. El primer feature es importante, porque el agente copiará ese estilo en los siguientes.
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
En un proyecto que ya existe, primero hay que entenderlo. Le pedimos al agente que lo explore y nos lo explique. Después sacamos las convenciones del código, pero las corregimos a mano, porque puede tomar código viejo como ejemplo. No hace falta documentar todo: se va documentando con cada cambio.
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
El comando crea la carpeta openspec y los comandos para Cursor. En specs queda escrito cómo funciona hoy el sistema. En changes están los cambios que estamos trabajando. En config.yaml ponemos las tecnologías y convenciones. El AGENTS.md no lo crea OpenSpec: lo escribimos nosotros.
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
Es un archivo que el agente lee para saber cómo se trabaja en el proyecto, como el manual que le daríamos a alguien que acaba de entrar. Lleva los comandos para correr y probar, y las convenciones. Debe ser corto y concreto. Si el agente repite un error, agregamos una línea para evitarlo.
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
Las reglas son instrucciones que Cursor toma en cuenta por sí solo. La diferencia con AGENTS.md es que una regla puede aplicar solo a ciertos archivos. En el ejemplo, globs indica que aplica únicamente a los archivos de la API. Se guardan en la carpeta .cursor/rules con extensión .mdc.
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
Una regla se puede olvidar; un permiso sí detiene al agente. Allow es lo que hace solo, como un commit, que es local y se puede deshacer. Ask es lo que debe consultar, como un push, porque ya lo ven otros. Deny es lo prohibido, como un force push, que puede borrar trabajo de otra persona.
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
Un hook es un script que corre antes de una acción del agente. Aquí le decimos a Cursor que, antes de un push, rebase, reset o un PR nuevo, ejecute nuestro script para decidir qué hacer. La opción failClosed significa que, si el script falla, el comando se bloquea por seguridad.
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
El script lee el comando que quiere correr el agente. Si es un force push, un rebase o un reset --hard, responde deny y lo bloquea. En los demás casos responde ask y nos pregunta. No es perfecto, porque un comando se puede escribir de muchas formas, así que también protegemos la rama main en GitHub.
-->

---

# Lo que nunca se comparte

- Contraseñas, tokens y llaves
- Datos reales de clientes
- Accesos a producción

Para probar, usa **datos inventados**.

<!--
Lo que escribimos en el chat se envía a un servicio externo. Por eso no debemos pegar contraseñas, tokens, datos reales de clientes ni accesos a producción. Para probar usamos datos inventados. Si un token se llega a filtrar, lo primero es revocarlo.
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
MCP es una forma estándar de conectar al agente con otras herramientas. El agente hace el pedido, el servidor MCP lo traduce y la herramienta responde. Así puede leer un ticket de Linear, un error de Sentry o un diseño de Figma sin que copiemos y peguemos la información.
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
Se configura con un archivo pequeño donde ponemos el nombre y la dirección del servidor. Si el archivo está en el proyecto, lo comparte todo el equipo. Si está en nuestra carpeta personal, solo lo usamos nosotros. Linear es un ejemplo; se puede usar otra herramienta.
-->

---

# MCP con cuidado

- Instala solo servidores confiables
- Da los permisos mínimos, de preferencia lectura
- No guardes tokens en el repo
- Conecta pocos: cada uno ocupa contexto

¿Ya existe un buen CLI? Úsalo. Para GitHub, `gh` suele bastar.

<!--
Cada conexión le da más acceso al agente, así que instalamos solo servidores confiables y con los permisos mínimos. Un ticket o una página pueden traer instrucciones maliciosas escondidas para el agente. También conviene conectar pocos, porque cada uno ocupa contexto. Si ya hay un buen comando de terminal, como gh, basta con eso.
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
Una skill es una receta: los pasos para hacer una tarea que se repite. En el ejemplo, le explica cómo crear un endpoint nuevo. La descripción es la parte más importante, porque con ella el agente decide cuándo usarla. Si es una skill hecha por alguien más, hay que leerla antes de instalarla.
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
Este cuadro resume las diferencias. La regla dice cómo trabajamos siempre. La skill explica cómo hacer una tarea específica. El MCP conecta con una herramienta externa. El permiso define qué puede hacer el agente y qué no. Aquí termina la preparación y empieza el flujo de trabajo.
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
Esta es la idea principal de toda la presentación. Primero acordamos qué se va a hacer, luego se hace por partes y al final se comprueba. Es mucho más barato corregir un plan que corregir código ya escrito. Si algo no cumple, se corrige y se vuelve a verificar.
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
OpenSpec nos ayuda a seguir ese orden con cinco pasos. Explore aclara la idea y es opcional. Propose escribe el plan. Apply programa. Verify compara el resultado con el plan. Archive lo guarda como documentación. Nosotros aprobamos entre un paso y otro. Verify se tiene que activar aparte en la configuración.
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
Con una sola frase, el agente prepara cuatro cosas: qué cambia y por qué, cómo debe comportarse, cómo se va a construir y la lista de tareas. Todavía no hay código. El equipo lo lee y corrige lo que falte o lo que sobre antes de empezar a programar.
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
Una spec describe el comportamiento con palabras simples: cuando pasa esto, entonces ocurre aquello. En el ejemplo, al quinto intento fallido la cuenta se bloquea 15 minutos. Como no es código, también la puede revisar alguien de producto. Además, cada escenario se puede convertir en un test.
-->

---

# Apply, Verify y Archive

- **Apply:** el agente avanza tarea por tarea y las marca
- **Verify:** compara el código con la spec
- **Archive:** la spec del cambio pasa a ser la del sistema

Verify no reemplaza tu revisión. **Prueba el cambio tú también.**

<!--
En Apply, el agente programa tarea por tarea y las va marcando. En Verify, compara el código con lo que dice la spec. En Archive, ese cambio pasa a formar parte de la documentación del sistema. Verify ayuda, pero no reemplaza nuestra revisión: hay que probar el cambio nosotros mismos.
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
No todo necesita el flujo completo. Un texto mal escrito se corrige directo, y un bug claro se arregla con un test y la corrección. OpenSpec conviene cuando es una función nueva, cuando cambia el comportamiento o cuando se tocan varias partes del sistema.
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
Compound Engineering, o CE, es otro flujo con la misma idea: aclarar, planear, hacer y guardar lo aprendido. Lo menciono para que lo reconozcan si lo ven. Lo que más destaca es Compound, que deja por escrito lo que costó resolver para que la próxima vez sea más fácil. Nosotros usaremos OpenSpec.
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
TDD es escribir el test antes que el código. Red: el test falla, porque la función todavía no existe. Green: se escribe lo mínimo para que pase. Refactor: se mejora el código sin romper el test. Con un agente es muy útil, porque el test le dice con exactitud cuándo terminó.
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
A veces el test falla y el agente, en lugar de arreglar el código, cambia el test. En el ejemplo, la cuenta debía quedar bloqueada y ahora el test acepta que no lo esté. Todo pasa, pero el error sigue ahí. Por eso revisamos primero los tests y ponemos una regla para evitarlo.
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
Cada cambio va en su propia rama, con commits pequeños, y se abre un PR que explica qué cambia y por qué. Luego lo revisan el CI, el bot y una persona antes de llegar a main. Como el agente escribe muy rápido, es importante mantener los PRs pequeños para poder revisarlos bien.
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
gh es la herramienta oficial de GitHub para la terminal. Permite leer issues, abrir PRs, ver si pasó el CI y leer comentarios. La ventaja es que el agente también la puede usar. Hay que recordar que lo hace con nuestra cuenta, así que todo queda a nuestro nombre.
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
CodeRabbit es un bot que revisa el PR y deja comentarios en pocos minutos. Encuentra errores y descuidos antes de que otra persona invierta tiempo. Pero también se equivoca, así que no se acepta todo: se evalúa cada comentario, se corrige si aplica y, si no aplica, se responde por qué.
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
Cada revisión cubre algo distinto. El CI comprueba que compile y pasen los tests. El bot busca errores. Una persona decide si el cambio tiene sentido para el negocio. Quien abre el PR es responsable del código, aunque lo haya escrito la IA. Si no lo podemos explicar, todavía no está listo.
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
CI es la revisión automática de cada cambio: lint, tests y build. CD es la entrega automática a producción cuando todo pasó. Después se monitorea y, si algo falla, se hace rollback, que es volver a la versión anterior. Con IA hay más cambios por día, y revisarlos a mano ya no alcanza.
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
Este archivo le dice a GitHub que, en cada PR, instale el proyecto y corra lint, tests y build. En el dibujo falló un test, así que el build ya no corrió y el merge quedó bloqueado. Para que de verdad bloquee, el check se debe marcar como obligatorio en GitHub. El ejemplo es para Node.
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
Herdr permite tener varios agentes trabajando y ver cuál avanza, cuál terminó y cuál espera una respuesta. Tiene versión de terminal y app de escritorio, que son programas separados. Cada agente usa su propio worktree, que es otra carpeta del mismo repo con su rama, para que no se estorben. Primero conviene dominar uno solo.
-->

---

# Errores comunes al empezar

- Pedir demasiado en un solo mensaje
- Aceptar código sin leerlo
- Insistir en una conversación que ya se perdió
- Instalar muchas herramientas el primer día

<!--
Estos son los errores más frecuentes. Pedir demasiado de una vez, aceptar código sin leerlo, seguir en una conversación que ya se confundió e instalar muchas herramientas al inicio. Si el agente falla dos veces en lo mismo, es mejor abrir una conversación nueva y explicar mejor el problema.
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
La idea es avanzar poco a poco. La primera semana se elige un proyecto piloto y se configura. La segunda se hace un cambio pequeño con OpenSpec. La tercera se suman CodeRabbit y CI. La cuarta se revisa qué funcionó. Medimos el tiempo por cambio y los bugs para saber si de verdad mejoramos.
-->

---
layout: cover
---

# Tú decides. El agente ejecuta. Los dos verifican.

¿Preguntas?

<!--
Para cerrar: nosotros decidimos qué se hace, el agente lo ejecuta y los dos verificamos el resultado. Las herramientas pueden cambiar, pero el orden se mantiene: primero el plan, luego el trabajo y al final la verificación.
-->
