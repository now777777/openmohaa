# OpenMoHAA - build Centinela (MOHAAX.CL)

Fork de [openmohaa/openmohaa](https://github.com/openmohaa/openmohaa) con cambios para la comunidad MOHAAX.CL. Licencia GPLv2, igual que el original.

## Cambios
- **Nombres de compañeros** (cgame): nombre y distancia sobre la cabeza de cada compañero, también tras paredes. Nunca muestra enemigos.
  Cvars: `cg_nametags` (1), `cg_nametags_dist` (3000), `cg_nametags_alpha` (0.85), `cg_nametags_showdist` (1).
- **Consola externa** en Windows (opción CMake `CENTINELA_CONSOLE`, activada): ventana con el log del juego para reportar errores.
- **Admin por RCON** (game, servidor): `mute <num>`, `unmute <num>`, `forceteam <num> <allies|axis|spectator>`. Solo consola/RCON.

Rama de trabajo: `centinela`.
