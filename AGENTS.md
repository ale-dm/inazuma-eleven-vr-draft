# IE Ultimate Team — instrucciones del proyecto

Web para montar un equipo de *Inazuma Eleven: Victory Road* con las cartas de `inazuma-draft` y exportarlo como mod de VictoryMods. Proyecto fan. React, TypeScript, Vite, Tailwind y oxlint, sin servidor propio. Todo en español.

- `src/components/`: pantallas. `src/lib/`: catálogo, alineación, exportación (`exportVictoryMods.ts`) y Supabase. `src/data/`: formaciones y equivalencias.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga con la skill `tarea`. No escribe código, ni usa subagentes de Claude salvo que el usuario los pida.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR.

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude. Delicado, a revisar entero: la exportación o las consultas a Supabase.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

Las de la tabla son comunes a varios proyectos: enlaces a la copia del servidor donde se trabaja (`/home/dev/skills-comunes`), y se cambian allí. Fuera de él no están: sigue `CONTRIBUTING.md`.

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

## Si algo falla

Pide el equipo que se exportó y el error de VictoryMods.

## Release

La versión está en `package.json`. Subir a `main` puede publicar la web.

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
