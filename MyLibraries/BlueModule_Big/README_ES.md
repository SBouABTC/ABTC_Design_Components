# BlueModule Big — librerías para KiCad 10

Generado a partir de `BlueModule_Big.kicad_pcb`.

## Contenido

- `BlueModule_Big.kicad_sym`: librería de símbolo en archivo único.
- `BlueModule_Big.kicad_symdir/`: alternativa de librería por directorio para KiCad 10.
- `BlueModule_Big.pretty/BlueModule_Big_Module.kicad_mod`: footprint para soldar el módulo sobre la PCB anfitriona.
- `BlueModule_Big_pinout.csv`: tabla de correspondencias.
- `BlueModule_Big_preview.svg`: vista superior para revisar orientación y numeración.
- `BlueModule_Big.3dshapes/3D_BM_Big.step`: modelo 3D incluido y centrado respecto al footprint.

## Geometría usada

- Contorno del módulo: **29,50 × 44,00 mm**.
- 34 contactos castellados, 17 por lado.
- Paso: **1,20 mm**.
- Centros de las filas: X = ±14,75 mm respecto al centro del módulo.
- Lands de la PCB anfitriona: **1,60 × 0,90 mm**. Cada land sobresale aproximadamente 0,80 mm fuera del borde del módulo para formar filete de soldadura.
- Origen del footprint: centro geométrico de la PCB del módulo.
- Vista y numeración: vista superior; pin 1 arriba a la izquierda, 1–17 hacia abajo; 18 abajo a la derecha y 18–34 hacia arriba.

## Instalación

1. En **Preferencias → Gestionar librerías de símbolos**, añade `BlueModule_Big.kicad_sym` con el alias `BlueModule_Big`.
2. En **Preferencias → Gestionar librerías de footprints**, añade la carpeta `BlueModule_Big.pretty` con el alias `BlueModule_Big`.
3. El símbolo ya referencia `BlueModule_Big:BlueModule_Big_Module`.
4. El modelo `3D_BM_Big.step` ya está incluido en `BlueModule_Big.3dshapes`.
5. En **Preferencias → Configurar rutas**, crea la variable `BLUEMODULE_BIG_3D_DIR` con el valor de esa carpeta. Por ejemplo:
   `D:\Programs\KiCad\MyLibraries\BlueModule_Big\BlueModule_Big.3dshapes`

## Keep-out de antena

El footprint incorpora un keep-out conservador desde el borde superior del módulo hasta Y = -6,60 mm en **todas las capas de cobre de KiCad (F.Cu, B.Cu e In1.Cu–In30.Cu)**, además de su contorno en `Cmts.User`.

Para el mejor comportamiento RF, coloca el extremo de antenas del módulo sobresaliendo del borde de la PCB anfitriona siempre que la mecánica lo permita.

## Revisión antes de fabricar

- Verifica el sentido del pin 1 con la marca circular de serigrafía.
- Comprueba la tolerancia real de fresado/castellado y ajusta el land de 1,60 mm si tu proceso de montaje necesita más o menos filete.
- Ejecuta ERC/DRC tras asignar el símbolo y colocar el footprint.

## Pinout

| Pin | Lado | Original | Señal |
|---:|:---:|:---:|:---|
| 1 | Left | J412.17 | `P2_10` |
| 2 | Left | J412.16 | `P0_01` |
| 3 | Left | J412.15 | `P2_07` |
| 4 | Left | J412.14 | `P2_09` |
| 5 | Left | J412.13 | `SWDIO` |
| 6 | Left | J412.12 | `SWCLK` |
| 7 | Left | J412.11 | `NRESET` |
| 8 | Left | J412.10 | `P0_02` |
| 9 | Left | J412.9 | `GND` |
| 10 | Left | J412.8 | `P2_08` |
| 11 | Left | J412.7 | `GND` |
| 12 | Left | J412.6 | `P1_12` |
| 13 | Left | J412.5 | `P1_09` |
| 14 | Left | J412.4 | `P1_10` |
| 15 | Left | J412.3 | `P2_06` |
| 16 | Left | J412.2 | `P0_00` |
| 17 | Left | J412.1 | `VCC` |
| 18 | Right | J411.17 | `GND` |
| 19 | Right | J411.16 | `UWB_IO7` |
| 20 | Right | J411.15 | `UWB_IO6` |
| 21 | Right | J411.14 | `UWB_IO5` |
| 22 | Right | J411.13 | `UWB_IO4` |
| 23 | Right | J411.12 | `UWB_IO3` |
| 24 | Right | J411.11 | `UWB_IO2` |
| 25 | Right | J411.10 | `UWB_IO1` |
| 26 | Right | J411.9 | `UWB_IO0` |
| 27 | Right | J411.8 | `P0_03` |
| 28 | Right | J411.7 | `P1_13` |
| 29 | Right | J411.6 | `GND` |
| 30 | Right | J411.5 | `P1_02` |
| 31 | Right | J411.4 | `P0_04` |
| 32 | Right | J411.3 | `VBAT` |
| 33 | Right | J411.2 | `P1_03` |
| 34 | Right | J411.1 | `VCC` |

## Corrección de compatibilidad KiCad 10

Se han eliminado las entradas de nivel superior `(embedded_fonts no)` que provocaban el error de carga de la librería. La misma corrección se ha aplicado al símbolo principal, a la copia `.kicad_symdir` y al footprint.

## Modelo 3D

El footprint contiene esta asociación:

```text
${BLUEMODULE_BIG_3D_DIR}/3D_BM_Big.step
```

El modelo STEP está incluido. El archivo original fue exportado desde la PCB completa con coordenadas absolutas; se han trasladado sus colocaciones de ensamblaje **−158,5600025 mm en X** y **+91,6576870 mm en Y** para situar el centro de la PCB del módulo en el origen del footprint. No se ha aplicado desplazamiento en Z: la cara inferior de la PCB del módulo queda en `Z = 0`.

La transformación del footprint queda limpia: `offset = 0,0,0`, `scale = 1,1,1` y `rotate = 0,0,0`. El contorno del PCB del STEP queda aproximadamente en X = ±14,75 mm e Y = ±22,00 mm, coincidente con el footprint.
