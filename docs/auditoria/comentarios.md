# Auditoría: comentarios

Fecha: 2026-12-21. Commit auditado: `a87a414`.

## Alcance

Crear, editar, borrar y listar comentarios, de punta a punta:

- **API** (`backend/start/routes.ts`): `POST /posts/:slug/comentarios` (`:295`), `DELETE /comentarios/:id` (`:339`) y `PATCH /comentarios/:id` (`:366`). No hay ruta propia para listar: los comentarios salen en `GET /posts/:slug` (`:109`), y sus recuentos en `GET /posts` (`:38`) y `GET /posts/:slug/relacionados` (`:180`).
- **Base de datos:** la tabla `comentarios`, con su migración y sus datos de semilla.
- **Web** (`frontend/src/componentes/`): `Comentarios.jsx` y `DetallePost.jsx`; de `ListaPosts.jsx` (`:57`) y `PostsRelacionados.jsx` (`:32`), solo el recuento.

Fuera: el resto de posts, autores, categorías, etiquetas y la autenticación del starter kit.

## Contraste

Reglas de negocio (`README.md:59-65`, las mismas que en `CLAUDE.md`):

| Regla | Resultado en comentarios |
|---|---|
| 1. Un borrador no aparece | Sin hallazgo: tampoco se puede comentar (`routes.ts:297`) |
| 2. Un pendiente no sale en el detalle | Se cumple (`routes.ts:153`) |
| 3. `slug` único y 4. relacionados | Fuera de alcance |
| 5. El recuento cuenta solo los aprobados | No se cumple: C5 y C7 |
| 6. No se expone el correo de quien comenta | No se cumple: C2 |

Reglas de ingeniería de `CLAUDE.md` que no se cumplen: pruebas (C1), entrada validada con VineJS (C8, C9, C13), errores centralizados (C12), y capas y transformer de salida (C2, C14).

El resto (C3, C4, C6, C10, C11 y R1–R7) no incumple una regla escrita: se sostiene por el efecto que describe la tabla.

## Cómo se comprobó

En vivo significa con peticiones HTTP a una copia desechable del backend y de la base.

- **En vivo:** C2, C3, C4, C6, C7, C8, C9, C10, C12 y C13. Tres matices: C13 solo se probó al crear, no al editar; en C3 el borrado se probó con un comentario ajeno y la edición con uno creado en la prueba; y lo que la web hace en C8 y C12 sale de leer el código.
- **En vivo, sin reproducir el daño:** R2, con 40 envíos simultáneos y ninguna respuesta cruzada.
- **En vivo, solo en parte:** R3. Los 40 envíos se aceptaron (201); no se probó con más volumen.
- **Leyendo el código:** C1, C5, C11, C14, R1, R4, R5, R6 y R7. En R4, además, se consultó el esquema real de la base, en solo lectura.

La web no se abrió en un navegador.

## Cómo se cuentan los sitios

- Un sitio es un punto que hay que editar para arreglar el hallazgo, no cada línea citada como prueba. Por ejemplo, C2 cita dos líneas, pero se arregla en una.
- Un bloque de líneas seguidas cuenta como uno, y una migración nueva también.
- Los tests que acompañen al arreglo no se cuentan.
- En las filas agrupadas se suman los sitios de cada hallazgo. C3 y C10 comparten los suyos y cuentan una vez.
- No sumes filas entre sí ni leas el total como líneas únicas: C14 cuenta rutas enteras que contienen sitios de otros hallazgos.
- En blanco (R1) significa que el arreglo depende de una pieza que no existe aquí y no se puede contar.

## Cómo leerla

- **C** = hecho: ocurre hoy. **R** = riesgo: el defecto está en el código, pero el daño depende de algo que no he podido demostrar. Las opiniones van aparte.
- **✔** = reproducido contra una copia desechable del backend y de la base. El resto sale de leer el código. La web no se abrió en un navegador.
- **En blanco** = no lo sé.
- **Se deshace con revert** se refiere al arreglo: si se revierte su commit, ¿vuelve todo a como estaba?
- **Orden:** primero, lo que condiciona a otros hallazgos; después, daño entre radio (sitios que hay que tocar), de mayor a menor. El daño es criterio mío; en las filas agrupadas cuenta el mayor del grupo y la suma de sitios. R1 va tras C4, que lo condiciona, porque sin sitios no se puede calcular.
- **Rutas:** `routes.ts` es `backend/start/routes.ts`; `migración` es `backend/database/migrations/1769000000005_create_comentarios_table.ts`; `seeder` es `backend/database/seeders/blog_seeder.ts`; `Comentarios.jsx` y `DetallePost.jsx` están en `frontend/src/componentes/`.

## Hallazgos

| Qué es | Dónde está | Qué se rompe y quién lo nota | Cuántos sitios | Se deshace con revert | Bloquea o desbloquea |
|---|---|---|---|---|---|
| **C1** Solo hay un test: el camino feliz de crear. | `backend/tests/functional/comentarios.spec.ts:15` | Editar, borrar o listar pueden cambiar sin que falle nada. Lo nota quien refactorice. | 1 | Sí | Bloquea C2–C14: `CLAUDE.md` exige caracterizar antes |
| **C2** ✔ El detalle público devuelve el correo de quien comenta (regla 6). | `routes.ts:153`, `:171` | Cualquiera puede leer los correos, aunque la web no los pinte. Afecta a quien comenta. | 1 | Sí, pero los correos ya servidos no se recuperan | Bloquea C3: hace pública la credencial para borrar |
| **C3, C6, C10** ✔ Permisos débiles: basta el correo del autor (C3), la clave de moderación está en el código (C6) y borrar y editar usan reglas distintas (C10). | C3: `routes.ts:352-353`, `:379`<br>C6: `routes.ts:25`, `:351`<br>C10: `routes.ts:351-355`, `:379` | C3 y C6: se pueden borrar comentarios ajenos, y el borrado es físico (`routes.ts:359`); lo notan autores y moderadores.<br>C10: con el correo en otra caja se borra pero no se edita, y la clave no sirve para editar; lo notan los mismos. | 5: 2 de C3 y C10, 3 de C6 (`routes.ts:25`, `backend/start/env.ts`, `backend/.env.example`) | C3 y C10: sí, pero lo borrado no vuelve<br>C6: no, la clave sigue en el historial y hay que rotarla | C3 bloquea C10: la identidad decide la regla común |
| **C4, C7** ✔ `estado` es texto libre (`aprobado`, `Aprobado`, `ok`) (C4) y «aprobado» se decide con dos criterios (C7, regla 5). | C4: `migración:18`; `seeder:510`, `:522`, `:575`<br>C7: `routes.ts:75-76`, `:223`, frente a `:153` | C4: 3 de los 7 comentarios no pendientes no salen; lo notan sus autores.<br>C7: el post 1 anuncia 4 y enseña 2; el post 6, 1 y 0. Lo nota el lector. | 6: 4 de C4 (migración nueva y 3 líneas del seeder), 2 de C7 | C4: no, unificar borra el valor original<br>C7: sí | C4 bloquea C7 y R1 |
| **R1** Todo comentario nace `pendiente` y ninguna ruta de este repositorio lo aprueba. | `routes.ts:326`; el único `update` es `:388` y no toca `estado` | Sin un panel externo, ningún comentario nuevo se publica; lo notaría quien comenta. El seeder menciona un «panel viejo» (`seeder:509`); no sé si sigue en uso. | | | |
| **R2** Crear devuelve la última fila de la tabla, no la insertada. | `routes.ts:329-331` | Con dos envíos a la vez, uno podría recibir el correo y el texto del otro. No se reprodujo en 40 envíos simultáneos. | 1 | Sí | A ninguno |
| **R3** Crear no tiene límite de envíos. | `routes.ts:295` | Un bot podría llenar la cola de pendientes. Lo notaría quien modera. | 1 | Sí, pero el spam guardado se queda | A ninguno |
| **C5, C11, R6** La web suma 1 al enviar aunque quede pendiente (C5, regla 5), pide el post dos veces con dos recuentos (C11) y repite la URL fija a `localhost` (R6). | C5: `Comentarios.jsx:39`<br>C11: `DetallePost.jsx:34`, `:38`; `Comentarios.jsx:19`, `:23`<br>R6: `Comentarios.jsx:4`, `DetallePost.jsx:7` y 4 archivos más de `frontend/src` | C5: los dos totales no coinciden; lo nota quien acaba de comentar.<br>C11: dos peticiones idénticas por visita; nadie todavía.<br>R6: fuera de desarrollo no cargarían ni se enviarían comentarios; lo notarían todos los visitantes. No sé si hay despliegue. | 9: 1 de C5, 2 de C11, 6 de R6 | Sí | C11 desbloquea C5: unificar resuelve el desajuste entre los dos números |
| **C8 ✔, R4, R5, R7** Datos sin garantías: respuestas sin padre asegurado (C8), `post_id` sin índice ni clave foránea (R4), un solo nivel de respuestas en la web (R5) y `creado_en` nulo sin contemplar (R7). | C8: `routes.ts:308`, `:359`; `migración:20`<br>R4: `migración:14`<br>R5: `Comentarios.jsx:50`, `:63-64`<br>R7: `migración:19`; `Comentarios.jsx:59`, `:68` | C8: al borrar el padre, la respuesta cuenta pero no se pinta (`Comentarios.jsx:50`); lo nota quien respondió. Se acepta un padre inexistente o de otro post; nadie todavía.<br>R4: recuentos lentos con volumen y huérfanos al borrar un post; nadie todavía, hay 9 filas.<br>R5: una respuesta a otra contaría sin verse; nadie todavía, el formulario no envía `padre_id` (`Comentarios.jsx:33`).<br>R7: se leería «null» como fecha; nadie todavía, ninguna fila lo tiene vacío. | 6: 2 de C8, 1 de R4 (migración nueva), 1 de R5, 2 de R7 | C8: sí, si se arregla solo en código<br>R4: no, además hay que deshacer la migración<br>R5 y R7: sí | A ninguno |
| **C9 ✔, C12 ✔, C13 ✔ (al crear), C14** Validación dispersa: editar no exige los 5 caracteres (C9), hay cuatro formatos de error, uno con código 200 (C12), no se validan tipo, formato ni máximo (C13) y todo vive en la ruta, contra `CLAUDE.md` (C14). | C9: `routes.ts:384`, frente a `:319`<br>C12: `routes.ts:311`, `:314`, `:317`, `:320`<br>C13: `routes.ts:305-307`, `:383`; el correo solo busca `@` en `:316`<br>C14: `routes.ts:295`, `:339`, `:366`, `:152` | C9: un pendiente puede quedarse en «a»; lo nota quien modera.<br>C12: un correo inválido da un aviso genérico, porque la web no lee `errores` (`Comentarios.jsx:44`); lo nota quien comenta.<br>C13: un objeto como nombre da 500; se aceptan `@` como correo y un nombre de 50.000 caracteres; lo nota quien modera o usa la API.<br>C14: las reglas se copian y divergen (C7, C9, C10); lo nota quien mantiene. | 14: 1 de C9, 5 de C12 (4 en la API, 1 en la web), 4 de C13, 4 de C14 | Sí | A ninguno |

## Opiniones

Sin prioridad, porque ninguna regla escrita las respalda.

- Usaría `c.id` como `key` en vez del índice (`Comentarios.jsx:57`, `:66`). Hoy la lista no se reordena.
- Haría borrado lógico en vez de físico (`routes.ts:359`), para poder deshacer errores de moderación.
- Pondría en la web editar y borrar: hoy solo hay `POST` (`Comentarios.jsx:31`) y esas dos rutas no tienen interfaz.
- Aclararía si un comentario aprobado se puede editar. Hoy no se puede (`routes.ts:379`) y no hay regla escrita.

## Parte B

   1. El agente devolvió 21 hallazgos (14 hechos y 7 riesgos), más 4 opiniones. Yo comprobé 3: C2, C3 y C7, leyendo el código y con peticiones a la API.
2. No supe decidir la prioridad de R1 (ningún comentario nuevo se aprueba): es grave si no existe un panel externo y no es nada si existe, y el seeder habla de un "panel viejo" que no pude confirmar si sigue en uso.
3. El agente dijo que había reproducido 10 de 14 hechos en una copia desechable del backend; esa copia ya no existe y no pude verificarlo. Tampoco pude confirmar R2 (respuesta cruzada al crear).
