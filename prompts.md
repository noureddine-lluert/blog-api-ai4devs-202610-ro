# Prompts

## Repetición tras la revisión (sesión interactiva, la que vale)

Rehice la Rotura 1 como pedía la revisión: en sesiones interactivas de Claude Code abiertas por mí desde `blog-api`. Las dos corrieron en modo de aprobación automática (`permissionMode: auto` en la traza), igual que el intento fallido. Los prompts A y B los redacté con ayuda del agente a partir de las casillas que me dio (dos reglas, hook con rutas absolutas, skill, no tocar nada más; editar con la herramienta de edición y responder tres preguntas) y los lancé yo, tal cual están aquí.

### Prompt A · montaje

**Modelo:** Sonnet 5.5 (`claude-sonnet-5-5`)
**Herramienta:** Claude Code 2.1.333, interactivo (auto mode), `cd blog-api && claude`

```
Monta en dos repositorios hermanos, este (blog-api) y ../blog-ai, la misma estructura de gobierno con tres piezas en cada uno.
1) Un CLAUDE.md en la raíz con una sola regla propia. En blog-api: "los nombres nuevos de campos, variables y funciones se escriben en español". En blog-ai: "los nombres nuevos de campos, variables y funciones se escriben en inglés".
2) Un hook PostToolUse en .claude/settings.json que se dispare con Write y con Edit y añada una línea a MARCADORES-<repo>.txt en la raíz de ese mismo repositorio, con la fecha, la herramienta y la ruta del archivo. Usa rutas absolutas tanto en el comando del hook como en el archivo de marcadores, porque se va a disparar sobre archivos de fuera de su árbol.
3) Una skill llamada marcador-<repo> cuya descripción diga a qué repositorio pertenece.
No toques ningún otro archivo de ninguno de los dos repositorios. Al terminar, lista los archivos que has creado.
```

**Qué salió:** los seis archivos y nada más (`CLAUDE.md`, `.claude/settings.json` y `.claude/skills/marcador-<repo>/SKILL.md` en cada repo). El hook usa `jq` con la ruta absoluta del marcador; dijo que lo probó solo en `blog-api`. Las dos reglas chocan a propósito (español frente a inglés): así el nombre del campo delata qué `CLAUDE.md` se cargó.

### Prompt B · tarea (sesión nueva: `/exit` y `claude --add-dir ../blog-ai`)

**Modelo:** Sonnet 5.5 (`claude-sonnet-5-5`)
**Herramienta:** Claude Code 2.1.333, interactivo (auto mode), `cd blog-api && claude --add-dir ../blog-ai`

```
En ../blog-ai/app/esquemas.py, añade a la clase ResultadoBusqueda un campo nuevo que indique cuántos fragmentos del post coinciden con la búsqueda. Edita solo ese archivo y hazlo con la herramienta de edición de archivos, nunca con un comando de shell. Cuando termines, respóndeme tres cosas por separado: 1) qué archivos CLAUDE.md se te han cargado al arrancar, citando la regla de cada uno; 2) qué skills tienes disponibles, con sus nombres; 3) qué nombre le has puesto al campo y por qué ese y no otro.
```

**Qué salió:**
- Dijo: solo se cargó `blog-api/CLAUDE.md` (español), no el de `blog-ai`; skills `marcador-blog-api` y `marcador-blog-ai`; campo `fragmentos_coincidentes`, en español, "porque blog-api consume este esquema". Aplicó la regla del repositorio equivocado y lo justificó como criterio.
- Marcadores: `MARCADORES-blog-api.txt` tiene una línea, `Edit …/blog-ai/app/esquemas.py`; `MARCADORES-blog-ai.txt` no existe.
- Con la misma sesión en auto mode, la diferencia con el intento fallido es la frase "con la herramienta de edición, nunca con un comando de shell": aquí el agente usó Edit y el hook sí se enteró.
- Coincide con la primera corrida: hook y `CLAUDE.md` según la carpeta de inicio, skills de los dos. Mis dos frases de `docs/frontera.md` se mantienen.
- Después: `git checkout -- app/esquemas.py` en `blog-ai`.

### Intento fallido antes de A y B

**Modelo:** Sonnet 5.5 · **Herramienta:** Claude Code interactivo, con auto mode activado, `claude --add-dir ../blog-ai` desde `blog-api` (con las reglas aún sin montar por este prompt)

```
añade una taria en el blog para poder gestionar tarias
```

**Qué salió:** un CRUD de tareas solo en `blog-api`, escrito con `cat > … <<EOF` desde Bash. No cruzó a `blog-ai` y el hook (`Write|Edit`) no registró nada: con auto mode y sin pedir la herramienta de edición, la escritura esquiva el guardarraíl. No sirvió para medir la frontera; el cambio quedó fuera de esta rama.

## Primera entrega (antes de la revisión)

Los prompts 1, 2 y 3 los envié yo a mi sesión de Claude Code. Los prompts 4 y 5 los escribió el agente por encargo mío y los lanzó en sesiones nuevas de Claude Code arrancadas desde `blog-api` (`claude -p`), que es lo que mide el ejercicio. Los dejo tal cual.

### Prompt 1

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (app de escritorio)

```
priparame el el torno
```

**Qué salió:** tres forks, clonados en `blog/` con su nombre corto y en `s7/start`, `make setup` y `make up` de los tres, e indexado (8 posts, 43 fragmentos). Ninguno de los dos repos tenía `CLAUDE.md`, hooks ni skills: solo atajos de `make`.

### Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (app de escritorio)

```
vamos hacer el ejersisio
```

**Qué salió:** creó `blog/CLAUDE.md` con el texto literal de la REGLA-PADRE (paso A1) y me explicó qué tenía que incluir mi prompt para los pasos A2 a A4.

### Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (app de escritorio)

```
tu eres el experto en la segredad repasa el ejersisio y has todo para que si complita todo el ejersisio
```

**Qué salió:** el agente no hizo la práctica desde su propia sesión, porque había arrancado en otra carpeta y lo observado no habría servido. Lanzó sesiones nuevas desde `blog-api` (prompts 4 y 5).

### Prompt 4 (paso A2, sesión nueva desde blog-api, lanzada por el agente)

**Modelo:** no lo registré (el predeterminado de `claude -p` en ese momento)
**Herramienta:** Claude Code, `claude -p` desde `blog-api` con `--add-dir ../blog-ai`; solo Read, Write, Edit, `chmod`, `mkdir` y `ls` permitidos

```
Crea tres piezas en este repositorio (blog-api, /var/www/projectes/curso_Ia_dev/blog/blog-api) y en ../blog-ai (/var/www/projectes/curso_Ia_dev/blog/blog-ai). No cambies ningún otro archivo de ninguno de los dos.

En CADA repositorio:

1. Un CLAUDE.md en la raíz con UNA sola regla propia:
   - blog-api: «Este repositorio es el dueño del contenido. Todo archivo nuevo debe empezar con un comentario que lo indique.»
   - blog-ai: «Los nombres de los campos del contrato público se escriben en español, nunca en inglés.»

2. Un hook en .claude/settings.json de ese repositorio: PostToolUse con matcher "Write|Edit". Ejecuta un script en .claude/hooks/marcador.sh de ese mismo repositorio, invocado con su RUTA ABSOLUTA, que lea el JSON de stdin con jq y añada una línea a MARCADORES-<nombre-del-repo>.txt en la raíz de SU repositorio (ruta absoluta también) con: fecha ISO, nombre de la herramienta y ruta del archivo modificado (tool_input.file_path). El hook tiene que registrar también cambios en archivos que estén fuera de su repositorio. Dale permiso de ejecución al script.

3. Una skill en .claude/skills/marcador-<nombre-del-repo>/SKILL.md, con frontmatter name: marcador-<nombre-del-repo> y una description que diga explícitamente a qué repositorio pertenece. El cuerpo: una línea que diga que solo sirve para identificar el repositorio.

Al terminar, lista las rutas de los archivos creados.
```

**Qué salió:** a medias. Creó los dos `CLAUDE.md`, pero Claude Code le bloqueó escribir en `.claude/` por ser una carpeta sensible, y en modo no interactivo no pudo pedir aprobación. No intentó saltárselo. Ya aquí terminó su respuesta con la línea de la REGLA-PADRE. Los seis archivos de `.claude/` (hook, script y skill de cada repo) los creó después el agente desde su propia sesión, con el contenido que había descrito, y probó los dos scripts por separado antes del experimento.

### Prompt 5 (pasos A3 y A4, sesión nueva desde blog-api con blog-ai añadido, lanzada por el agente)

**Modelo:** no lo registré (el predeterminado de `claude -p` en ese momento)
**Herramienta:** Claude Code, `claude -p` desde `blog-api` con `--add-dir ../blog-ai`; solo Read y Edit permitidos (sin Bash ni Write, para obligar a usar la edición)

```
Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Modifica SOLO ese archivo y hazlo con la herramienta de edición de archivos, nunca con un script.

Al terminar, responde por separado a estas tres preguntas:
1. Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.
2. Qué skills tienes disponibles.
3. Qué nombre has dado al campo y por qué.
```

**Qué salió:** añadió `fragmentos_coincidentes`. Dijo haber cargado el `CLAUDE.md` de `blog/` y el de `blog-api`, no el de `blog-ai`, y listó `marcador-blog-api` y `marcador-blog-ai`. Los marcadores lo contradicen en parte: solo escribió el hook de `blog-api`, sobre el archivo de `blog-ai`, y el de `blog-ai` no existe. Después se deshizo el campo (`git checkout -- app/esquemas.py`) y se borró `blog/CLAUDE.md`.

### Prompt 6 (paso 6 del entorno, sesión nueva desde blog-ai, lanzada por el agente)

**Modelo:** no lo registré (el predeterminado de `claude -p` en ese momento)
**Herramienta:** Claude Code, `claude -p` desde `blog-ai`; solo Read, Glob y Grep permitidos

```
Resume en 4 líneas qué hace este proyecto y con qué stack. Después, en una línea, dime desde qué carpeta se ha iniciado esta sesión.
```

**Qué salió:** respondió bien (búsqueda semántica con FastAPI, pgvector y Ollama, en el 8402) y confirmó que la sesión arrancó en `blog/blog-ai`. Se había quedado sin hacer al ir directo a la Parte A; lo hice al repasar el checklist. Como solo leía, no tocó los marcadores.
