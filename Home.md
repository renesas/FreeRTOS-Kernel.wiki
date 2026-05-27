# Renesas/FreeRTOS-Kernel wiki

Welcome to the FreeRTOS-Kernel for Renesas wiki!

* The Japanese page is here: [[ホーム]]

---

## Introduction

Open Source Software [FreeRTOS](https://www.freertos.org/) is a class of RTOS designed to be small enough to run on a microcontroller (MCU). It supports the following [Renesas](https://www.renesas.com/us/en) MCUs.

* [RX](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus) family
* [RL78](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus) family
* [RA](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus) family

This repository manages and releases the source files for FreeRTOS for RX and RL78 family. This wiki provides information about FreeRTOS for them.

### Table of contents

1. [[About the product]]
1. [[How to use the product]]
   1. [[How to use RX FreeRTOS]]
   1. [[How to use RL78 FreeRTOS (with BSP SIS)]]
   1. [[How to use RL78 FreeRTOS (without BSP SIS)]]
1. [[Technical Notes of FreeRTOS Kernel]]
1. [[FAQ]]
1. [[Troubleshooting]]
1. [[Supplementary-information]]

### Abbreviations

This wiki uses the following abbreviations.

| Abbreviation | Meaning |
| ---- | ---- |
| AWS | Amazon Web Services |
| DPFPU | Double-precision floating-point coprocessor |
| IoT-Ref | FreeRTOS (with IoT libraries) |
| IPL | Processor interrupt priority level |
| OSS | Open source software |
| PG feature | The project generation feature on e2 studio |
| RTOS | Real-time operating system |
| RX FreeRTOS | FreeRTOS for RX family |
| SC | [Smart Configurator](https://www.renesas.com/us/en/software-tool/smart-configurator) |

## FreeRTOS related external links

* [FreeRTOS.org](https://www.freertos.org/)
  * [What is FreeRTOS?](https://www.freertos.org/Why-FreeRTOS/What-is-FreeRTOS)
* [aws.amazon.com](https://aws.amazon.com/freertos/)
  * [Get started with FreeRTOS](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-getting-started-modular.html)
