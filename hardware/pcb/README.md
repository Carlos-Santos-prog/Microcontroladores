# PCB · Carrito DELTA

Placa controladora del carrito, diseñada en **KiCad** alrededor de un
**ESP32-S3**.

![Vista del PCB](img/PCB.png)

## Estructura

| Carpeta | Contenido |
| --- | --- |
| [`kicad/`](kicad/) | Proyecto `PCB_DELTA_Car` (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`) y sus hojas jerárquicas. |
| [`img/`](img/) | Render del PCB y mapa de pines del ESP32-S3. |

## Hojas del esquemático

| Hoja | Contenido |
| --- | --- |
| `PCB_DELTA_Car.kicad_sch` | Hoja raíz del proyecto. |
| `ESP32_S3.kicad_sch` | Microcontrolador ESP32-S3 y desacoplos. |
| `Entrada-VBATT.kicad_sch` | Entrada de batería y protecciones. |
| `Reguladores.kicad_sch` | Reguladores AP63205 (buck) y LD1117S33 (LDO 3.3 V). |
| `Puente-H.kicad_sch` | Puente H DRV8871 para los motores. |
| `Servos.kicad_sch` | Salidas para los servos. |
| `Encoder.kicad_sch` | Lectura de encoders con sensores Hall A1101x. |
| `Sensores.kicad_sch` | Conectores para sensores ToF, sensor de temperatura y encoder. |
| `Buzzer.kicad_sch` | Alerta sonora. |
| `LEDs.kicad_sch` / `LEDs_out.kicad_sch` | Indicadores LED y salidas. |
| `USB_C.kicad_sch` | Conector y alimentación USB-C. |

## Mapa de pines

![Pines ocupados del ESP32-S3](img/ESP_Pines_ocupados.png)

## Cómo abrirlo

1. Instalar [KiCad 9.0+](https://www.kicad.org/).
2. Abrir `kicad/PCB_DELTA_Car.kicad_pro`.

> Las copias de respaldo automáticas de KiCad no se versionan en el repositorio.
