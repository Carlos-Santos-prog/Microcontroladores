# Carrito DELTA · Microcontroladores

Carrito a control remoto con monitoreo y control de velocidad, dirección con
geometría Ackermann, sensores anti-choque, alertas visuales y sonoras, y
telemetría en la pantalla del mando. Proyecto del curso de Microcontroladores
(ITLA), construido alrededor de un **ESP32-S3**.

## Características

- **Control remoto** de velocidad y dirección.
- **Dirección Ackermann** con servo.
- **Medición de RPM** y estimación de velocidad con encoder.
- **Monitoreo de temperatura** de los motores e indicador LED.
- **Protección térmica** y **parada de seguridad** por pérdida de comunicación.
- **Sensores ToF** para detección de obstáculos y **modo seguro** anti-choque.
- **LED RGB y buzzer** con patrones para cada estado.
- **Telemetría** en la pantalla del mando.

## Participantes

Equipo Delta · ITLA. El detalle de cada integrante está en
[`documentacion/INTEGRANTES.md`](documentacion/INTEGRANTES.md).

| Nombre | Matrícula | Rol |
| --- | --- | --- |
| Elvis A. Encarnación Ramírez | 2025-0441 | Diseño mecánico |
| Johniel David Peña Bencosme | 2024-0725 | Programación |
| Gabriel Rodríguez Arredondo | 2025-0445 | Mecánica de movimiento |
| Carlos Alexander Arias Santos | 2025-0510 | Diseño electrónico (PCB) |
| Lia Marie Hernández Corsino | 2025-0452 | Documentación y asistencia de programación |
| Rayvelis Martínez Salcedo | 2024-2223 | Diseño electrónico asociado |

## Estructura del repositorio

```
.
├── documentacion/           Requisitos, integrantes, descripción e ideas
├── hardware/
│   ├── pcb/                 Diseño electrónico en KiCad
│   │   ├── kicad/           Proyecto PCB_DELTA_Car y hojas del esquemático
│   │   └── img/             Renders y pinout del ESP32-S3
│   └── mecanica/
│       ├── caja/            Modelos de la caja (FreeCAD)
│       └── base-carrito/    Base superior del chasis (DXF)
└── README.md
```

## Documentación

| Documento | Contenido |
| --- | --- |
| [SRS Delta v1](documentacion/SRS_Delta_v1_educational.docx) | Especificación de requisitos (IEEE-830): funcionales, hardware y comunicación. |
| [Proyecto carrito DELTA](documentacion/Proyecto_carrito_DELTA.docx) | Descripción y planteamiento del producto. |
| [Ideas sueltas](documentacion/Ideas%20sueltas.docx) | Notas y requisitos preliminares. |

## Hardware

- **MCU:** ESP32-S3.
- **Driver de motores:** DRV8871 (puente H).
- **Alimentación:** entrada VBATT con AP63205 (buck) y LD1117S33 (LDO 3.3 V).
- **Sensores:** encoder con sensores Hall A1101x, sensor de temperatura y conectores para módulos ToF.
- **Actuadores:** 2 motores DC + servo de dirección.
- **PCB:** proyecto KiCad en [`hardware/pcb`](hardware/pcb).
- **Mecánica:** caja en FreeCAD y base del chasis en DXF, en
  [`hardware/mecanica`](hardware/mecanica).

## Cómo abrir el PCB

1. Instalar [KiCad 9.0+](https://www.kicad.org/).
2. Abrir `hardware/pcb/kicad/PCB_DELTA_Car.kicad_pro`.

## Estado

En desarrollo. Los documentos describen la versión `Delta_v1_educational` de
octubre de 2026.
