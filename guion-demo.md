# Guion de la demo: catálogo de usuarios

Partimos de una app de Rails que ya existe y le agregamos una pantalla para ver y crear usuarios, usando Cursor y OpenSpec.

**La historia:** Cafetería Tres Nubes es una empresa ficticia. Su panel interno ya tiene login, pero hoy los usuarios se agregan desde un archivo. La oficina necesita hacerlo desde una pantalla.

## Antes de la demo

### 1. Instala las herramientas (Mac)

```bash
brew install git gh mise node
mise install ruby@3.3.14
npm install -g @fission-ai/openspec@1.10.0
gh auth login
```

Cursor se descarga desde https://cursor.com.

> **Usa OpenSpec 1.10.0, no la última versión.** Desde la 2.x cambian los nombres de los comandos, y las skills se instalan para toda la computadora en lugar de quedar en el proyecto.

### 2. Comprueba que todo responde

```bash
gh auth status
mise exec ruby@3.3.14 -- ruby -v   # ruby 3.3.14
node -v                            # 22.20 o mayor
openspec --version                 # 1.10.0
```

### 3. Prepara una copia para la demo

Así el proyecto original queda limpio y puedes ensayar las veces que quieras.

```bash
cd ~/Projects/Personal
gh repo clone acortes-r/demo-rails-openspec demo-en-vivo
cd demo-en-vivo
mise exec ruby@3.3.14 -- bin/setup --skip-server
mise exec ruby@3.3.14 -- bin/rails test
```

Los 7 tests deben pasar.

### 4. Deja abierto

- Cursor, en la carpeta `demo-en-vivo`
- Una terminal con la app corriendo: `mise exec ruby@3.3.14 -- bin/dev`
- El navegador en http://localhost:3000

Usuario de prueba: `ana@example.com` / `password123`

---

## La demo

### Paso 1. Muestra la app

En el navegador, inicia sesión.

**Explica:** esta app ya existe y funciona. Tiene login, pero no hay dónde ver ni crear usuarios.

### Paso 2. Pide al agente que la explique

En Cursor, modo **Ask**:

```text
Explícame este proyecto en pocas líneas: para qué sirve, cómo se corre, cómo se prueba y qué le falta. Cita los archivos que usaste.
```

**Explica:** en modo Ask no cambia nada. Antes de tocar un proyecto, primero lo entendemos.

### Paso 3. Inicializa OpenSpec

En la terminal:

```bash
git switch -c catalogo-usuarios
openspec init --tools cursor --language Spanish
```

Muestra las carpetas nuevas, `openspec/` y `.cursor/`. Después recarga Cursor para que aparezcan los comandos: `Cmd+Shift+P` → **Developer: Reload Window**.

**Explica:** en `openspec/` quedarán los planes y las specs. En `.cursor/` están los comandos que vamos a usar.

### Paso 4. Crea el AGENTS.md

Crea el archivo `AGENTS.md` en la raíz y pega:

```md
# Tres Nubes: administración de usuarios

Panel interno en Rails 8 con SQLite y Bootstrap. El contexto del negocio está en `README.md`.

## Comandos

Usa siempre Ruby 3.3.14 con este prefijo:

- Tests: `mise exec ruby@3.3.14 -- bin/rails test`
- Linter: `mise exec ruby@3.3.14 -- bin/rubocop`

## Convenciones

- Código y tests en inglés; textos de la pantalla en español
- Specs y propuestas de OpenSpec en español
- Usa Bootstrap, que ya está en el proyecto
- No agregues gemas sin preguntar
- Usa solo datos inventados
```

**Explica:** es el manual de bienvenida del agente. Es corto y dice cosas concretas.

### Paso 5. Crea una regla

Crea `.cursor/rules/tests.mdc` y pega:

```md
---
description: Forma de trabajar con tests
alwaysApply: true
---

- Escribe primero el test y comprueba que falla
- Después escribe el código mínimo para que pase
- No cambies un test existente para que pase
```

Guarda el avance:

```bash
git add .
git commit -m "Set up OpenSpec, AGENTS.md and testing rule"
```

**Explica:** `AGENTS.md` describe el proyecto. La regla dice cómo queremos trabajar. Las dos se comparten por Git.

### Paso 6. Pide el plan

En Cursor, abre una conversación nueva en modo **Agent**:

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

Abre `openspec/changes/` y muestra:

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

```text
/opsx-apply
```

Revisa los comandos que el agente quiera correr antes de aprobarlos.

**Explica:** avanza tarea por tarea y las va marcando en `tasks.md`. Primero escribe el test y después el código.

### Paso 9. Verifica

En la terminal:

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

```text
/opsx-archive
```

Si pregunta si quieres sincronizar las specs, responde que sí. Después, en la terminal:

```bash
git add .
git commit -m "Add user catalog"
```

Muestra `openspec/specs/`.

**Explica:** el cambio ya es parte de la documentación del sistema. La próxima persona, o el próximo agente, sabrá cómo funciona.

### Cierre

> Primero hicimos el plan, luego el trabajo y al final la verificación. El agente escribió el código, pero nosotros decidimos qué hacer y comprobamos que quedara bien.

---

## Si algo falla

| Problema | Qué hacer |
|---|---|
| No aparecen los comandos `/opsx-` | Recarga Cursor y revisa que exista `.cursor/commands/` |
| Error de versión de Ruby | Usa el prefijo `mise exec ruby@3.3.14 --` |
| El puerto 3000 está ocupado | `mise exec ruby@3.3.14 -- bin/dev -p 3001` |
| La app pide correr migraciones | `mise exec ruby@3.3.14 -- bin/rails db:migrate` |
| El agente se sale del plan | Detenlo y escribe: "Sigue solo las tareas de tasks.md" |
| El agente tarda mucho | Usa la copia de tu ensayo, ya terminada |

**Consejo:** ensaya la demo completa en otra carpeta y consérvala. Si algo falla en vivo, abres esa copia y sigues explicando desde ahí.
