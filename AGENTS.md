# IE Ultimate Team — instrucciones del proyecto

Web para montar un equipo de *Inazuma Eleven: Victory Road* con las cartas de `inazuma-draft` y exportarlo como mod de VictoryMods. Proyecto fan. React, TypeScript, Vite, Tailwind y oxlint, sin servidor propio. Todo en español.

- `src/components/`: pantallas. `src/lib/`: catálogo, alineación, exportación (`exportVictoryMods.ts`) y Supabase. `src/data/`: formaciones y equivalencias.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga. No escribe código.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR. Si eres tú, salta a [Skills](#skills).

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude.

### Si eres Claude

Para hacer una tarea o elegir la siguiente, carga la skill `tarea` (`/tarea`): trae el orden y la plantilla del encargo.

1. **Gasta poco contexto.** Abre como mucho 2 o 3 ficheros; si hace falta buscar más, que lo haga el `programador`.
2. **Encarga con `delegate_task`**, con `target`: `{ "providerInstanceId": "opencode", "model": "opencode-go/deepseek-v4.1-flash", "options": { "variant": "high" } }`. Una tarea, un encargo; en paralelo solo si son independientes y con `isolation: "worktree"`. No uses subagentes de Claude salvo que el usuario los pida.
3. **El encargo se entiende solo**: el `programador` no ve la conversación. T3 ya lo arranca con su rol (`default_agent` en `opencode.json`), pero en `full-access` no cuentes con los permisos de su cabecera.
4. **Espera el aviso de T3**, sin consultar el estado. Al terminar, lee el diff una vez: entero si toca la exportación o las consultas a Supabase; si es enorme, las partes delicadas. No repitas sus pruebas si el CI está verde.
5. **Si hay fallos, una ronda de correcciones** con la lista completa. Si sigue mal, replantea el encargo.
6. Si OpenCode Go falla o se queda sin cuota, dilo y pregunta; no cambies de modelo ni programes tú.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

| Tema | Skill |
|---|---|
| Encargar una tarea de principio a fin (solo Claude) | `tarea` |
| Investigar un fallo (solo Claude) | `fallo` |
| Apuntar una idea como issue (solo Claude) | `idea` |
| Pruebas manuales pendientes (solo Claude) | `probar` |
| Documentación (y al cerrar cualquier cambio) | `docs-proyecto` |
| Rama, commit y PR | `git-pr` |
| Release, versión, tag, subir a `main` | `release` |

Crea una skill técnica cuando un tema tenga reglas que se repiten o un fallo que ya ha pasado dos veces, no antes. Añade aquí su fila.

## Dónde mirar

- `docs/SIGUIENTES_PASOS.md`: estado, prioridades y decisiones abiertas. `docs/planificacion/ERRORES.md` y `DEUDA_TECNICA.md`: problemas conocidos. `TAREAS.md`: lo que hay que hacer o probar a mano.
- `docs/CHANGELOG.md`: qué ha cambiado. `CONTRIBUTING.md`: ramas, PR y releases.
- `README.md`: cómo funciona y de dónde salen los datos.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- Comparte la base de datos de `inazuma-draft`, **solo para leer**. Un cambio de datos se hace en aquel proyecto.
- El formato del `.zip` es el de VictoryMods: no cambies nombres ni estructura sin comprobarlo con un equipo real.
- Una carta sin equivalencia en el juego se avisa; no se inventa.

## Comprobar

`nice -n 19 npm run check`: lint, tipos y compilación. No hay tests: si tocas la exportación, añade el primero.

## Antes de dar un cambio por terminado

- ¿El `.zip` se carga en VictoryMods? Solo se puede probar en el PC: dilo.
- ¿Y con un equipo incompleto o una carta sin equivalencia?
- `npm run check` en verde.
- El cambio, en `docs/CHANGELOG.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- La clave de Supabase del código es la pública; cualquier otra es un secreto.
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `main` ni a `developer`. No despliegues si no te lo piden.
