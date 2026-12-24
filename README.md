# Advanced Dungeons & Dragons: Slayer · 3DO · v1.0 — Traducción al castellano

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/3do/slayer)**.

Traducción al castellano de Advanced Dungeons & Dragons: Slayer para 3DO. Crea un personaje, configura la mazmorra y explora sus pasillos en primera persona.

🎁 Un regalo de Navidad para quienes disfrutáis explorando mazmorras. ¡Feliz Navidad y a por más traducciones en 2027!

[Descargar el parche v1.0](https://github.com/johanderohan/slayer-3do-traduccion-es/releases/tag/v1.0)

## Cómo jugar

1. Comprueba el BIN estadounidense sin modificar. Debe ser una pista MODE1/2352 de 355.951.680 bytes.
2. Aplica `Slayer.3DO.ES.v1.0.xdelta` con xdelta3 y guarda el resultado como `Slayer.bin` en otra carpeta.
3. Copia el CUE junto a ese BIN y cambia su línea FILE a `FILE "Slayer.bin" BINARY`. Conserva los demás campos.
4. Abre el CUE en Opera e inicia una partida nueva. PV indica los puntos de vida y AL, el alimento. (F) y (M) indican el sexo del personaje.

```sh
xdelta3 -d -s "Slayer (USA).bin" Slayer.3DO.ES.v1.0.xdelta Slayer.bin
```

| BIN | MD5 |
|---|---|
| Original | `36b80760efe39e9cecb23c0aa25d4771` |
| Traducido | `f919c87f2b0d0bb8bbdbd996c02fdc6a` |

## Cambios de la versión 1.0

El parche traduce desde el inglés de la edición estadounidense los menús, las fichas de personaje, los ajustes de la mazmorra, el mapa, el inventario, las criaturas, los conjuros y los avisos de combate y guardado. Se ha adaptado la letra del juego para incluir tildes, eñes y signos de apertura.

## En revisión

Probado desde partida nueva en Opera con la BIOS Panasonic FZ-10. Se comprobaron la selección y creación de personaje, el mapa, el inventario, tres niveles de magia, las opciones, el combate y el guardado y la carga.

Se repitieron 100 ciclos del inventario y 50 del aviso de carga sin pérdida progresiva de memoria en las muestras. Se ajustaron los avisos de combate para nombres largos. La imagen obtenida al aplicar el parche coincide byte a byte con la probada.

Trabajo con asistencia de IA, sin revisión humana independiente. No se ha completado la aventura ni se ha probado en consola real.

Se conservan los vídeos originales. No se ha detectado diálogo en ellos. Los créditos mantienen los cargos en inglés. El teclado de nombres mantiene el alfabeto del juego.

El gestor de memoria se ha revisado de forma estática. Quedan sin comprobar el acceso al final jugando y parte de los objetos, criaturas y conjuros.

SHA-256 del parche 2c5e70864175b7387be29b692cadfec7169cf7ba1a82540d22a42c7b82c4c72b

## Créditos y aviso legal

Traducción no oficial y sin ánimo de lucro de johanderohan. Se distribuye únicamente el parche. Los derechos del juego y las marcas pertenecen a sus titulares. Rótulos con DejaVu y X11 6×10.
