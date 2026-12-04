# Cambios de seguridad de esta copia

Copia: `KendallSolis/lemo-opuscar`, rama `limpio`, basada en `lemomo-ai/lemo-opuscar` commit `439b98a` (2026-11-26).
Revisión: 2026-12-03. Antivirus (Windows Defender) sin amenazas. Licencia: propia (sin licencia estándar reconocida por GitHub; ver `LICENSE`).

## Qué se quitó o cambió

| Qué | Archivo | Por qué |
|---|---|---|
| Se quitó la auto-actualización (`git fetch` + `git reset --hard` en cada uso) | `plugin/skills/lemo-opuscar/scripts/setup.sh` | Bajaba la versión original encima de la copia revisada, código e instrucciones del agente incluidos. Ahora se actualiza a mano con `git pull`, después de revisar. |
| El repo por defecto es esta copia (`KendallSolis/lemo-opuscar`), no el original | `setup.sh` (`REPO`) | Si alguna vez clona, que sea la copia limpia. |
| Ya no clona la librería en `~/lemo-opuscar`: si falta `LEMO_OPUSCAR_HOME`, se detiene y avisa | `setup.sh` | Escribía fuera de las carpetas permitidas. |
| El agente pide permiso antes de `setup.sh deps` y antes de instalar paquetes de un estilo | `plugin/skills/lemo-opuscar/SKILL.md` | Antes lo lanzaba solo, en segundo plano, con paquetes sin versión fija (npm, PyPI y un navegador). |
| "Mis estilos" van en `$LIB/my-styles/` en vez de `~/lemo-my-styles/` (ignorado por git) | `AGENTS.md`, `MY-STYLES.md`, `plugin/skills/lemo-opuscar/SKILL.md`, `tools/directory/SKILL.md`, `.gitignore` | Escribía fuera de las carpetas permitidas. |

## Cómo se usa

- Variable de entorno de usuario `LEMO_OPUSCAR_HOME=C:\Users\kenda\proyectos\open-source\lemo-opuscar` (la pone el instalador `.ps1`).
- La primera vez, `sh setup.sh deps` instala Node, Chromium headless y Python **dentro de esta carpeta** (`node_modules`, `.venv`). Después conviene congelar versiones: `.venv/Scripts/python -m pip freeze > requirements.lock`.

## Qué NO se tocó

- `DIRECTOR.md` §13 (regla de mapas con postura política): sigue igual. Reescríbela si haces videos con mapas para clientes.
- Voz en chino y estilos ✦: usan servicios externos solo si los pides. `LEMO_FETCH=0` apaga las descargas automáticas de sonidos y modelos.

## Pruebas

`setup.sh` en modo informe (sin `deps`): con `LEMO_OPUSCAR_HOME` y la marca `lemo.managed` ya no actualiza (el commit quedó igual y no se perdió ningún cambio). Sin la variable, fuera del repo, se detiene con el aviso. Sintaxis revisada con `sh -n`.
