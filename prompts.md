
## Prompt 1

**Modelo:** Opus 5.5 Medium
**Herramienta:** Claude Code

```
Audita solo la funcionalidad de comentarios (API, base de datos y web). No modifiques nada salvo docs/auditoria/comentarios.md. Cada hallazgo lleva archivo y línea; sin ellos no lo escribas. Separa hechos, riesgos y opiniones, y agrupa los repetidos. Haz la tabla con: qué es, dónde está, qué se rompe y quién lo nota, cuántos sitios, si se deshace con revert y a qué bloquea. Ordena por precedencia y después daño entre radio. Deja en blanco lo que no sepas.
```

**Qué salió:** escribió `docs/auditoria/comentarios.md` con 14 hechos, 7 riesgos y 4 opiniones, cada uno con archivo y línea; dijo haber reproducido 10 de los 14 hechos en una copia desechable del backend, y dejó la Parte B con candidatos suyos.

## Prompt 2

**Modelo:** Opus 5.5 Medium
**Herramienta:** Claude Code

```
Reformatea docs/auditoria/comentarios.md sin cambiar el contenido de los hallazgos: deja una sola tabla de 6 columnas (Qué es, Dónde está, Qué se rompe y quién lo nota, Cuántos sitios, Se deshace con revert, Bloquea o desbloquea), con el id dentro de "Qué es". Quita las columnas "#" y "Daño ÷ radio". Ordena primero por lo que condiciona a otros hallazgos y después por daño entre radio. Agrupa los repetidos para que la tabla quepa en una pantalla (unas 8-10 filas), manteniendo archivo y línea. No toques la Parte B ni otros archivos.
```

**Qué salió:** dejó la tabla de hallazgos con 6 columnas, sin las columnas «#» ni «Daño ÷ radio».

Prompt 3

## Prompt 3

**Modelo:** Opus 5.5 Medium
**Herramienta:** Claude Code

```
Añade al principio de docs/auditoria/comentarios.md, antes de la tabla, cuatro secciones cortas: Alcance (rutas de la API, tabla y archivos de la web), Contraste (con las reglas del README y de CLAUDE.md), Cómo se comprobó (en vivo con peticiones o leyendo el código, por hallazgo) y Cómo se cuentan los sitios. No cambies la tabla ni la Parte B.
```

**Qué salió:** añadió las cuatro secciones sin tocar la tabla ni la Parte B ni otros archivos; el contraste con las reglas del README da C5 y C7 contra la regla 5 y C2 contra la 6, y avisó de que varios hallazgos no tienen regla escrita.