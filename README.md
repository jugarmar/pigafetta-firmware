# pigafetta-firmware

Firmware embebido del sistema Pigafetta.

Parte del proyecto [Pigafetta](https://github.com/jugarmar/pigafetta).

## Estructura

- **buoy/** — Firmware del controlador maestro (navegación, comunicaciones, gestión energética, misión).
- **rov/** — Firmware o adaptaciones sobre el controlador del CPS-5.
- **shared/** — Código compartido:
  - **protocols/** — Protocolo de comunicación boya-ROV.
  - **drivers/** — Drivers de sensores y actuadores.
  - **libs/** — Utilidades comunes.
