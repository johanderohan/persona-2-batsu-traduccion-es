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

Última versión: **[v1.3](https://github.com/johanderohan/persona-2-batsu-traduccion-es/releases/tag/v1.3) · En revisión**.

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
- Los vídeos, incluido el aviso de ficción del principio.

### Comprobaciones y trabajo pendiente

Los siete mapas se leen y descomprimen completos desde el disco traducido. Un jugador confirmó que los mapas ya cargaban en la v1.2.

Se probó el arranque en Beetle PSX hasta el prólogo. En una escena de diagnóstico se mostraron seis conversaciones de Rengedai, las opciones de Igor, el rumor de Toro y la indicación del mes. Las zonas correspondientes no se recorrieron en partida.

Se verificaron los 59 mensajes de rumores y se midieron los rótulos de análisis en el disco. Queda comprobar la separación de esos rótulos en el propio menú.

No se ha podido reproducir el espacio adicional tras «Suou» con el apellido predeterminado.

La traducción y las pruebas se han hecho con asistencia de IA. Quedan pendientes una partida completa, la revisión humana independiente y las pruebas en consola real.

En versiones anteriores también se probaron el menú de campo y el guardado y la carga en Kismet.

## Cambios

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
   - **Linux / macOS**: `xdelta3 -d -s "original.bin" Persona.2.Batsu.ES.v1.3.xdelta "Persona 2 - Batsu (ES).bin"`
5. Comprueba que el BIN resultante tiene el MD5 **`f595638fdd12986d4680cdd4a0279b6e`** (v1.3)
   y 754.761.504 bytes (es algo más grande que el original).
6. Crea un CUE para el nuevo BIN, por ejemplo `Persona 2 - Batsu (ES).cue`:

   ```
   FILE "Persona 2 - Batsu (ES).bin" BINARY
     TRACK 01 MODE2/2352
       INDEX 01 00:00:00
   ```

7. Carga el CUE en tu emulador y empieza una partida nueva.

Aplica el parche sobre el **BIN japonés original**, no sobre una copia ya parcheada.

SHA-256 del parche v1.3 — `066a80faa91daf914579a53e6bb579177784b88bfd7069791d21063dedf76d67`

## Aviso

Este proyecto es una traducción hecha por afición, sin ánimo de lucro y sin relación alguna
con Atlus ni SEGA. Aquí no se distribuye el juego ni ninguna parte de él: solo un parche que
modifica una copia que ya tengas.

Si eres el titular de los derechos y quieres que retire esto, abre una incidencia y lo hago.
