# Persona 2: Batsu (Eternal Punishment) — Traducción al español

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/playstation/persona-2-batsu)**.

Traducción al **español de España** de *Persona 2: Batsu* (ペルソナ2 罰, PlayStation, 2000),
el RPG de Atlus que en Occidente se conoce como *Eternal Punishment*. Es la continuación de
[*Persona 2: Tsumi*](https://github.com/johanderohan/persona-2-tsumi-traduccion-es), que también
está traducido. Se ha traducido directamente del japonés.

La traducción se distribuye como **parche**. No incluye el juego: necesitas tu propia copia
japonesa para aplicarlo.

## Estado

Última versión: **[v1.12](https://github.com/johanderohan/persona-2-batsu-traduccion-es/releases/tag/v1.12) · En revisión**.

| Parte | Estado |
|---|---|
| Guion de eventos y diálogos de los mapas de la ciudad | 9.853 mensajes traducidos |
| Contacto con demonios, charlas de Persona y presentaciones de las Personas | 7.153 textos traducidos |
| Menús, objetos, demonios, habilidades, avisos, tarjeta de memoria y nombres de lugar | 3.749 textos traducidos |
| Mapas de las mazmorras y de la ciudad | Traducidos |
| Respuestas que se escriben con el teclado (acertijos y nombres) | Adaptadas a letras latinas |
| Caracteres españoles | **á é í ó ú ü ñ Á É Í Ó Ú Ü Ñ ¡ ¿ « »** |
| Revisión durante una partida | Parcial (ver abajo) |

Detalles técnicos:

- Fuente proporcional nueva, con el mismo color y sombra que la original.
- Los textos se codifican con parejas de letras por celda para que quepan en la memoria de la
  consola.
- Las respuestas que hay que escribir con el teclado admiten mayúsculas y minúsculas y un
  máximo de 8 letras, como en el original.

Se quedan como en el original:

- El logotipo, «PRESS ANY BUTTON», el menú del título y demás rótulos gráficos en inglés
  («SAVE», «LOAD», «CONFIGURATION MENU», «FILE», «TIME»…).
- Los vídeos. El aviso de ficción previo al prólogo ya se muestra en castellano.

### Comprobaciones y trabajo pendiente

Los siete mapas se leen y descomprimen completos desde el disco traducido. Un jugador confirmó que los mapas ya cargaban en la v1.2.

Las rutinas de lectura del juego, ejecutadas en un entorno de prueba, detectaron fallos en la v1.3 al cargar las tres presentaciones y los datos de sonido de Kinnara. En la v1.4 pasaron las pruebas de lectura de 164 presentaciones y 256 grupos de contacto.

En Beetle PSX se probó el arranque y se mostraron textos de la v1.4 en el prólogo mediante una prueba de diagnóstico. Queda confirmar en una partida normal la invocación en la Velvet Room y el encuentro con Kinnara, Mo Shoboo y Cockatrice.

Se verificaron los 59 mensajes de rumores y se midieron los rótulos de análisis en el disco. Queda comprobar la separación de esos rótulos en el propio menú.

En Beetle PSX se verificaron el aviso inicial y el prólogo. En una escena de diagnóstico se probaron las ramas de acierto y error del Jugador empedernido, los diálogos revisados y el apellido importado. Queda comprobar en partida la entrega del encargo y el proceso completo de importación.

La traducción y las pruebas se han hecho con asistencia de IA. Quedan pendientes una partida completa, la revisión humana independiente y las pruebas en consola real.

En versiones anteriores también se probaron el menú de campo y el guardado y la carga en Kismet.

## Cambios

### v1.12

- Corregido el bloqueo al leer el borrador de circular en la planta B2 de la fábrica.
- Se evitan otros dos fallos de lectura en un aviso y un diálogo de Katsuya.
- Se acorta el rótulo de la parte trasera del auditorio en el parque Aoba y se revisan frases de Ellie, Baofu y el diseñador de joyas.

Se probaron los 249 bloques de eventos comunes con la rutina de lectura del juego en un emulador de CPU. En la 1.11 fallaban tres, incluido el borrador. En la 1.12 se leen los 249. El texto se comprobó en una ventana de prueba de Beetle PSX. Falta recorrer la fábrica y probar la puerta en una partida normal.

### v1.11

- Se corrige el solape de la tercera respuesta al hablar con Taranis y otros demonios sobre el daño a la naturaleza.
- Se unifica la escritura de Wang Long en 19 textos.
- Se corrigen la frase del gato negro y los signos de exclamación de Ellie, Trish y el hombre con aire de erudito, entre otros.

En Beetle PSX se han comprobado las respuestas y los diálogos en una ventana de prueba del prólogo. Se ha cargado una partida anterior y se ha guardado en un segundo archivo, que se recuperó al reiniciar. Falta repetir las conversaciones en sus escenas originales y probar en consola.

### v1.10

- Se alinean los comandos del menú de campo en dos columnas, incluido el acceso a Opciones.
- El menú de Opciones y el submenú de memoria del cursor usan las mismas columnas. Se ajustan los encabezados de Fondos y Mensajes y se traduce el título de Opciones.

En Beetle PSX se han revisado el acceso desde el menú de campo, las opciones de giro, la memoria del cursor y los diez fondos. Se ha cargado una partida anterior, se ha guardado en otro archivo y se ha vuelto a cargar tras reiniciar.

### v1.9

- El aviso de comprobación de la tarjeta al arrancar cabe dentro del cuadro. El aviso que aparece durante la partida usa el mismo texto.
- En Opciones, los botones R1 y R2 se alinean con la segunda columna en ambos sentidos de giro. Las opciones de vibración y memoria del cursor muestran «Sí» y «No».

### v1.8

- Se corrigen nombres de lugares que se veían mal al cargar partidas de las versiones 1.5 y 1.6. El cambio afecta a la pantalla de selección. No necesitas sobrescribir las partidas para leer los nombres.
- Se ha ajustado el nombre de Ellie en las tablas de personajes para evitar el hueco antes de la «e» final.

Conserva una copia de la tarjeta y carga desde el juego. Queda pendiente comprobar a Ellie en un combate real.

### v1.7

- Se añaden los signos de apertura en cinco exclamaciones de Ellie y la tilde de «menú».
- En la joyería, «Coste de fabricación» pasa a «Coste» para dejar espacio al precio.
- Shogo aclara que el jefe quiere que herede su local de sushi.
- Ulala se refiere al chico del comité de disciplina en el refugio.

### v1.6

- Se da más margen a 32 diálogos del inicio y se acorta la pregunta sobre la importación de datos de Tsumi.
- En Opciones se separan los números de los nombres de los fondos. Se acortan los rótulos «Dragón» y «Jack en B/N».
- Se ha probado la transferencia de una partida de Tsumi 1.7 en Beetle PSX. Los nombres importados se conservan al guardar y volver a cargar en Batsu.

### v1.5 (20-12-2026)

- El Jugador empedernido ya reconoce Gonzo, Gonzou y Satsuma en la misión de búsqueda de personas.
- Se ajustan las comprobaciones de nombres alternativos en otras búsquedas y el espacio tras «Suou» al importar nombres de Innocent Sin.
- Se traduce el aviso de ficción del inicio y se acorta la cartela del despacho del comisario en Konan.
- Se recupera el nombre del hablante en continuaciones de diálogo y se corrigen las frases sobre el Dragón Amarillo, los zapatos, Sugimoto y la operación Yiqing.

### v1.4 (16-12-2026)

- Se corrige la carga de la invocación de Poltergeist en la Velvet Room y del contacto con Kinnara en combate.
- También se corrigen las presentaciones de Fuuma Kotarou y Tenjiku Tokubei y se evita que las cabeceras de contacto queden partidas entre sectores.
- Se eliminan prefijos como «Objeto/», «Tarot/» y «Técnica/» de descripciones y mensajes de recompensa.
- Se acortan las respuestas sobre el contenido de la caja y se corrige la puntuación de dos mensajes de cartas.
- Se revisan las concordancias de Xaphan, Igor, Trish y Baofu, y el texto del museo tras el incendio.

### v1.3 (15-12-2026)

- Los diálogos de Rengedai ya caben en el cuadro al hablar con la anciana de Alaya, el Aristócrata del Sushi y el Caballero silencioso.
- Se ajustan los textos de Ulala, Baofu y el joven de la perfumería. Se añaden pausas en 117 fragmentos para evitar que las líneas se salgan por abajo.
- Se acortan 35 rumores, incluido el de Toro sobre las cartas mágicas del Castillo del Tiempo.
- La fan de Wang Long indica que se puede escribir el mes del 1 al 12. Se corrige «polisía» por «policía».
- Se acortan los títulos de Igor y varios rótulos del análisis de demonios y Personas.

### v1.2 (13-12-2026)

- Se corrige la lectura incompleta de los siete mapas de distrito, probable causa de la pantalla negra al salir del instituto.
- Se ajustan los diálogos del instituto para que las últimas frases se lean dentro del cuadro.
- Se acortan respuestas en 116 menús de contacto con demonios para evitar que se solapen las columnas.
- Los policías usan el nombre JOKER en las siete réplicas donde lo llamaban «Comodín».

### Versiones anteriores

- **v1.1** (25-09-2026):
  - Se traducen los nombres de zonas y salas del mapa de las mazmorras y los rótulos del mapa
    de la ciudad, que en la v1.0 salían como letras sin sentido.
  - Se traducen otros textos que seguían en japonés: el primer mensaje de los cofres, la lista
    de encargos de búsqueda de personas, avisos de combate y la opción «Devolver» de la Velvet
    Room, entre otros.
  - Más espacio entre «FILE» y el número de archivo en el mensaje de carga.
  - Terminología revisada frente a la traducción de *Persona 2: Tsumi* («Museo de la Ciencia
    del Cielo», «Devolver», «zoroástrico»…).
  - Unas 130 correcciones de sentido, erratas, ortotipografía y coherencia.
- **v1.0** (25-09-2026): primera versión.

## Cómo aplicar el parche

1. Descarga el parche `.xdelta` de la sección **[Releases](../../releases)**.
2. Consigue tu copia de **Persona 2: Batsu (Japón) (Disco 1)**, SLPS-02825, en formato BIN/CUE
   de una sola pista.
3. **Comprueba que tu copia es la correcta** antes de nada:

   | | |
   |---|---|
   | Archivo | `Persona 2 - Batsu - Eternal Punishment (Japan) (Disc 1).bin` |
   | Tamaño | 725.145.120 bytes |
   | MD5 | `bb9a4558e7ab72bd5e32fcdd46c2363a` |

   ```bash
   md5sum "Persona 2 - Batsu - Eternal Punishment (Japan) (Disc 1).bin"            # Linux
   md5 "Persona 2 - Batsu - Eternal Punishment (Japan) (Disc 1).bin"               # macOS
   CertUtil -hashfile "Persona 2 - Batsu - Eternal Punishment (Japan) (Disc 1).bin" MD5   # Windows
   ```

   Si no coincide, el parche fallará o dará un resultado corrupto.
4. Aplica el parche con una de estas herramientas:
   - **Windows**: [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)
   - **Linux / macOS**: `xdelta3 -d -s "original.bin" Persona.2.Batsu.ES.v1.12.xdelta "Persona 2 - Batsu (ES).bin"`
5. Comprueba que el BIN resultante tiene el MD5 **`3976a70ba16fea1c576628328fbc6d08`** (v1.12)
   y 754.763.856 bytes (es algo más grande que el original).
6. Crea un CUE para el nuevo BIN, por ejemplo `Persona 2 - Batsu (ES).cue`:

   ```
   FILE "Persona 2 - Batsu (ES).bin" BINARY
     TRACK 01 MODE2/2352
       INDEX 01 00:00:00
   ```

7. Carga el CUE en tu emulador y empieza una partida nueva.

Aplica el parche sobre el **BIN japonés original**, no sobre una copia ya parcheada.

SHA-256 del parche v1.12 — `8cb02c8a1d039b21fef5afe4f7c8864b1a2970c2295c15e74bc64399162ece01`

## Aviso

Este proyecto es una traducción hecha por afición, sin ánimo de lucro y sin relación alguna
con Atlus ni SEGA. Aquí no se distribuye el juego ni ninguna parte de él: solo un parche que
modifica una copia que ya tengas.

Si eres el titular de los derechos y quieres que retire esto, abre una incidencia y lo hago.
