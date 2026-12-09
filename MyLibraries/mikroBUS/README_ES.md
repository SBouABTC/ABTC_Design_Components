# mikroBUS para KiCad 10

Libreria de proyecto para implementar un **socket host mikroBUS** para placas MikroE.

## Contenido

- `mikroBUS.kicad_sym`: simbolo `mikroBUS_Host_Socket`.
- `mikroBUS.pretty/MIKROE-4247_mikroBUS_16_TH.kicad_mod`: footprint recomendado para el socket monolitico THT **MIKROE-4247**.
- `mikroBUS.pretty/mikroBUS_Socket_Generic_2x1x08_P2.54mm_THT.kicad_mod`: alternativa para dos tiras hembra THT 1x8 estandar.
- `sym-lib-table` y `fp-lib-table`: entradas de biblioteca de proyecto.

## Instalacion

1. Copia `mikroBUS.kicad_sym` y la carpeta `mikroBUS.pretty` al directorio del proyecto.
2. En **Preferences > Manage Symbol Libraries > Project Specific Libraries**, anade `mikroBUS.kicad_sym` con nickname `mikroBUS`.
3. En **Preferences > Manage Footprint Libraries > Project Specific Libraries**, anade `mikroBUS.pretty` con nickname `mikroBUS`.
4. Las tablas incluidas son para proyectos nuevos. No sobrescribas tablas existentes; combina sus entradas.

## Pinout y numeracion

La numeracion sigue la del socket oficial MIKROE-4247, en sentido antihorario visto desde la cara superior de la PCB:

| Pad | Senal | Posicion | Pad | Senal | Posicion |
|---:|:---|:---|---:|:---|:---|
| 1 | AN | izquierda, arriba | 16 | PWM | derecha, arriba |
| 2 | RST | izquierda | 15 | INT | derecha |
| 3 | CS | izquierda | 14 | RX | derecha |
| 4 | SCK | izquierda | 13 | TX | derecha |
| 5 | MISO | izquierda | 12 | SCL | derecha |
| 6 | MOSI | izquierda | 11 | SDA | derecha |
| 7 | +3V3 | izquierda | 10 | +5V | derecha |
| 8 | GND | izquierda, abajo | 9 | GND | derecha, abajo |

Todos los pines del simbolo son `passive`, apropiado para un conector y sin conflictos ERC por la asignacion de GPIO o alimentaciones.

## Geometria

- Paso entre pines de cada fila: **2.54 mm**.
- Separacion entre filas: **22.86 mm**.
- Footprint MIKROE-4247: taladros **0.90 mm**, conforme al dibujo recomendado del fabricante.
- Footprint generico: taladros **1.00 mm**, pads **1.70 mm**, y dos modelos 3D estandar de KiCad 10.

El simbolo tiene asignado por defecto el footprint `mikroBUS:MIKROE-4247_mikroBUS_16_TH`. Puedes cambiarlo por el footprint generico desde las propiedades del simbolo.

No se incluye el socket SMD MIKROE-4248/4319, ya que usa un patron de pads diferente.
