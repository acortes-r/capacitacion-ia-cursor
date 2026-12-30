# Guion de la demo: catálogo de usuarios

Partimos de una app de Rails que ya existe y le agregamos una pantalla para ver y crear usuarios, usando el CLI de Cursor y OpenSpec.

**La historia:** Cafetería Tres Nubes es una empresa ficticia. Su panel interno ya tiene login, pero hoy los usuarios se agregan desde un archivo. La oficina necesita hacerlo desde una pantalla.

## Antes de la demo

Los comandos son para **Ubuntu** (probados en 24.04).

### 1. Paquetes del sistema

```bash
sudo apt update
sudo apt install -y git curl wget ca-certificates tzdata build-essential libssl-dev libyaml-dev zlib1g-dev libffi-dev libreadline-dev
```

### 2. GitHub CLI

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
wget -nv -O /tmp/gh.gpg https://cli.github.com/packages/githubcli-archive-keyring.gpg
sudo install -m 644 /tmp/gh.gpg /etc/apt/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install -y gh
```

### 3. Ruby y Node

Usamos mise, que instala versiones de lenguajes sin tocar las del sistema.

```bash
curl -fsSL https://mise.run/bash | sh
source ~/.bashrc
mise use -g node@22
mise install ruby@3.3.14
```

### 4. OpenSpec

```bash
npm install -g @fission-ai/openspec@1.10.0
```

> **Usa la 1.10.0, no la última versión.** Desde la 2.x cambian los nombres de los comandos, y las skills se instalan para toda la computadora en lugar de quedar en el proyecto.

### 5. CLI de Cursor

```bash
curl -fsS https://cursor.com/install | bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

El comando para abrirlo es `agent`.

> Cursor ahora se anuncia como **Grok Build**, y su sitio también ofrece otro CLI llamado `grok`. Este guion usa `agent`.

### 6. Inicia sesión

Los dos comandos abren el navegador:

```bash
gh auth login
agent login
```

Si es una computadora nueva, dile a Git quién eres:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@example.com"
```

### 7. Comprueba que todo responde

```bash
gh --version
node -v                            # 22.20 o mayor
mise exec ruby@3.3.14 -- ruby -v   # ruby 3.3.14
openspec --version                 # 1.10.0
agent --version
agent status                       # debe mostrar tu cuenta
```

### 8. Prepara una copia para la demo

Así el proyecto original queda limpio y puedes ensayar las veces que quieras.

```bash
cd ~
gh repo clone acortes-r/demo-rails-openspec demo-en-vivo
cd demo-en-vivo
mise exec ruby@3.3.14 -- bin/setup --skip-server
mise exec ruby@3.3.14 -- bin/rails test
```

Los 7 tests deben pasar.

### 9. Deja abiertas tres terminales en `~/demo-en-vivo`

| Terminal | Para qué | Comando |
|---|---|---|
| 1 | La app | `mise exec ruby@3.3.14 -- bin/dev` |
| 2 | El agente | `agent` (se abre en el paso 2) |
| 3 | Git, tests y ver archivos | |

Abre también http://localhost:3000 en el navegador. Usuario de prueba: `ana@example.com` / `password123`

---

## La demo

### Paso 1. Muestra la app

En el navegador, inicia sesión.

**Explica:** esta app ya existe y funciona. Tiene login, pero no hay dónde ver ni crear usuarios.

### Paso 2. Pide al agente que la explique

En la terminal 2, abre el agente en modo Ask:

```bash
agent --mode ask
```

Si pregunta si confías en la carpeta, acepta. Después pega:

```text
Explícame este proyecto en pocas líneas: para qué sirve, cómo se corre, cómo se prueba y qué le falta. Cita los archivos que usaste.
```

Al terminar, sal con `Ctrl+C` dos veces.

**Explica:** en modo Ask no cambia nada. Antes de tocar un proyecto, primero lo entendemos.

### Paso 3. Inicializa OpenSpec

En la terminal 3:

```bash
git switch -c catalogo-usuarios
openspec init --tools cursor --language Spanish
ls -A . openspec .cursor
```

**Explica:** en `openspec/` quedarán los planes y las specs. En `.cursor/` están los comandos que vamos a usar.

### Paso 4. Crea el AGENTS.md con un prompt

En la terminal 2, abre el agente. Así también carga los comandos nuevos:

```bash
agent
```

Pega:

```text
Crea un archivo AGENTS.md en la raíz del proyecto. Primero revisa el README y el código para que todo lo que escribas sea cierto.

Debe incluir:
- Qué es el proyecto, en una o dos líneas
- Los comandos para correr los tests y el linter, siempre con el prefijo "mise exec ruby@3.3.14 --"
- Las convenciones: código y tests en inglés, textos de la pantalla en español, specs de OpenSpec en español, usar Bootstrap, no agregar gemas sin preguntar y usar solo datos inventados

Máximo 30 líneas. No cambies ningún otro archivo.
```

En la terminal 3, revisa el resultado:

```bash
cat AGENTS.md
```

**Explica:** es el manual de bienvenida del agente. Lo escribió él, pero nosotros lo revisamos: si algo está mal aquí, lo repetirá en cada tarea.

### Paso 5. Crea una regla con un prompt

En la misma conversación:

```text
Crea una regla de Cursor en .cursor/rules/tests.mdc que aplique siempre (alwaysApply: true), con una descripción corta y estos tres puntos:

- Escribe primero el test y comprueba que falla
- Después escribe el código mínimo para que pase
- No cambies un test existente para que pase

No agregues nada más ni cambies otros archivos.
```

Si pide permiso para escribir el archivo, acéptalo. Debe quedar parecido a esto:

```md
---
description: Forma de trabajar con tests
alwaysApply: true
---

- Escribe primero el test y comprueba que falla
- Después escribe el código mínimo para que pase
- No cambies un test existente para que pase
```

En la terminal 3, revisa y guarda el avance:

```bash
cat .cursor/rules/tests.mdc
git status
git add .
git commit -m "Set up OpenSpec, AGENTS.md and testing rule"
```

**Explica:** `AGENTS.md` describe el proyecto. La regla dice cómo queremos trabajar. Las dos se comparten por Git.

### Paso 6. Pide el plan

En la terminal 2, sal del agente con `Ctrl+C` dos veces y ábrelo otra vez. Así empieza una conversación nueva, con el `AGENTS.md` y la regla ya cargados:

```bash
agent
```

Pega:

```text
/opsx-propose Catálogo de usuarios: una pantalla con la lista de usuarios (nombre y correo) y un formulario para crear uno nuevo con nombre, correo y contraseña.

- Solo puede entrar quien inició sesión
- Todos los campos son obligatorios
- El correo no se puede repetir
- La contraseña lleva mínimo 8 caracteres
- Los mensajes de error van en español
- Agrega un enlace en la barra superior

No incluyas editar, borrar ni roles.
```

**Explica:** todavía no hay código. El agente solo está preparando el plan.

### Paso 7. Revisa el plan con el grupo

En la terminal 3:

```bash
openspec list
find openspec/changes -name "*.md"
```

Abre cada archivo con tu editor, o con `less`, y revisa:

| Archivo | Qué revisar |
|---|---|
| `proposal.md` | Que no agregue cosas que no pedimos |
| `specs/` | Que estén el correo repetido y la contraseña corta |
| `design.md` | Que no agregue gemas |
| `tasks.md` | Que los tests vayan antes que el código |

Si algo falta, pídelo en el chat. Por ejemplo:

```text
En las tareas, pon cada test antes de su código.
```

**Explica:** este es el momento más barato para corregir. Aquí se cambia una línea; después habría que cambiar código.

### Paso 8. Aplica el plan

En la terminal 2:

```text
/opsx-apply
```

Revisa los comandos que el agente quiera correr antes de aprobarlos.

En la terminal 3 puedes ver el avance con `openspec list`.

**Explica:** avanza tarea por tarea y las va marcando en `tasks.md`. Primero escribe el test y después el código.

### Paso 9. Verifica

En la terminal 3:

```bash
mise exec ruby@3.3.14 -- bin/rails test
mise exec ruby@3.3.14 -- bin/rubocop
git status
git diff
```

En el navegador, entra al catálogo y prueba:

1. Crear a **Luis Prueba**, `luis@example.com`, contraseña `password123`. Debe aparecer en la lista.
2. Crear otro con el mismo correo. Debe mostrar un error.
3. Crear uno con la contraseña `123`. Debe mostrar un error.
4. Cerrar sesión y abrir la dirección del catálogo. Debe mandar al login.

**Explica:** los tests ayudan, pero también lo probamos nosotros. Quien entrega el cambio responde por él.

### Paso 10. Archiva y guarda

En la terminal 2:

```text
/opsx-archive
```

Si pregunta si quieres sincronizar las specs, responde que sí. Después, en la terminal 3:

```bash
git add .
git commit -m "Add user catalog"
find openspec/specs -name "*.md"
```

Abre la spec que aparece en la lista.

**Explica:** el cambio ya es parte de la documentación del sistema. La próxima persona, o el próximo agente, sabrá cómo funciona.

### Cierre

> Primero hicimos el plan, luego el trabajo y al final la verificación. El agente escribió el código, pero nosotros decidimos qué hacer y comprobamos que quedara bien.

---

## Si algo falla

| Problema | Qué hacer |
|---|---|
| `agent: command not found` | Corre `source ~/.bashrc` o abre otra terminal |
| No aparecen los comandos `/opsx-` | Sal de `agent` y ábrelo otra vez en la carpeta del proyecto. Revisa que exista `.cursor/commands/` |
| Error de versión de Ruby | Usa el prefijo `mise exec ruby@3.3.14 --` |
| El puerto 3000 está ocupado | `mise exec ruby@3.3.14 -- bin/dev -p 3001` |
| La app pide correr migraciones | `mise exec ruby@3.3.14 -- bin/rails db:migrate` |
| El agente se sale del plan | Detenlo con `Ctrl+C` una vez y escribe: "Sigue solo las tareas de tasks.md" |
| El agente tarda mucho | Usa la copia de tu ensayo, ya terminada |

**Consejo:** ensaya la demo completa en otra carpeta y consérvala. Si algo falla en vivo, abres esa copia y sigues explicando desde ahí.
