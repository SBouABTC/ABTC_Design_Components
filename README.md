# ABTC_Design_Components

Repositorio de bibliotecas de componentes y recursos para el diseño de esquemas y placas de circuito impreso (PCB), orientado principalmente a **KiCad**.

Reúne **símbolos de esquema, huellas para PCB (footprints) y modelos 3D** de componentes comerciales y módulos propios de ABTC, como las familias **BlueModule** y **Glaz**. Su objetivo es centralizar estos recursos y facilitar su reutilización en distintos proyectos de hardware.

## Organización del repositorio

| Ruta | Contenido |
| --- | --- |
| [MyLibraries/](MyLibraries/) | Bibliotecas organizadas principalmente por referencia de componente o nombre de módulo. También incluye recursos para antenas, conectores, logotipos y fabricación de PCB. |
| [3dmodels/](3dmodels/) | Colección de modelos 3D de componentes y módulos, principalmente en formato STEP (`.step` y `.stp`), con algunas colecciones agrupadas en carpetas `.3dshapes`. |

Los modelos 3D también pueden encontrarse dentro de la carpeta de cada componente en `MyLibraries/`. Algunas bibliotecas incluyen instrucciones de instalación, tablas de pines, dibujos o documentación adicional.

## Recursos incluidos

- **Módulos propios:** [BlueModule Big](MyLibraries/BlueModule_Big/), [BlueModule Compact](MyLibraries/BlueModule_Compact/), [BlueModule Neo Compact](MyLibraries/BlueModule_Neo_Compact/) y [Glaz GSM](MyLibraries/Glaz_GSM/), entre otros.
- **Microcontroladores y conectividad:** componentes Nordic nRF52, nRF53, [nRF54L15](MyLibraries/NRF54L15-QFAA-R/), [nRF7002](MyLibraries/NRF7002-QFAA-R/) y [nRF9151](MyLibraries/nRF9151/), además de STM32, interfaces Ethernet como [W5500](MyLibraries/W5500/) y componentes UWB.
- **Alimentación y protección:** reguladores, convertidores DC/DC, cargadores de batería, MOSFET, diodos y protecciones.
- **Sensores, memorias y periféricos:** sensores ópticos y de movimiento, memorias Flash, pantallas y lectores de códigos.
- **Conectores y elementos de PCB:** USB, FPC/FFC, RF, SIM, conectores de batería, antenas, fiduciales, taladros de montaje y [huellas de panelización](MyLibraries/Panelization.pretty/).

## Formatos principales

| Formato | Uso |
| --- | --- |
| `.kicad_sym` | Bibliotecas de símbolos para esquemas. |
| `.pretty/` con archivos `.kicad_mod` | Bibliotecas de huellas para PCB. |
| `.step`, `.stp` y `.wrl` | Modelos 3D para visualizar componentes y conjuntos. |
| `.lib`, `.dcm` y `.mod` | Símbolos, documentación y huellas en formatos heredados de KiCad. |

El contenido disponible varía entre componentes: no todas las carpetas incluyen símbolo, huella y modelo 3D. Conviven archivos de distintas generaciones de KiCad y bibliotecas documentadas específicamente para KiCad 10; consulta el README de cada componente cuando exista.

## Uso con KiCad

1. Clona el repositorio o descarga una copia:

   ```bash
   git clone https://github.com/SBouABTC/ABTC_Design_Components.git
   ```

2. Busca el componente por su referencia en `MyLibraries/`.
3. En **Preferencias → Gestionar bibliotecas de símbolos**, añade su archivo `.kicad_sym`.
4. En **Preferencias → Gestionar bibliotecas de huellas**, añade la carpeta `.pretty` correspondiente. Puedes registrar las bibliotecas a nivel global o solo para el proyecto.
5. Comprueba que el campo **Footprint** del símbolo coincide con el nombre de biblioteca y la huella registrados.
6. Revisa la asociación del modelo 3D y ajusta su ruta a la ubicación de tu copia del repositorio. Algunas bibliotecas utilizan variables de ruta o referencias procedentes de otros proyectos.

Por ejemplo, la biblioteca [GD25WB256EWIGR](MyLibraries/GD25WB256EWIGR/) contiene el símbolo `GD25WB256EWIGR.kicad_sym`, la carpeta de huellas `GD25WB256EWIGR.pretty` y el modelo `GD25WB256EWIGR.step`.

Para los módulos con instrucciones específicas, como [BlueModule Big](MyLibraries/BlueModule_Big/README_ES.md) y [BlueModule Compact](MyLibraries/BlueModule_Compact/README.txt), sigue su documentación para configurar las rutas y asociaciones.
