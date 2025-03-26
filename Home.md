# Renesas/FreeRTOS-Kernel wiki

Welcome to the FreeRTOS-Kernel for Renesas wiki!

* The Japanese page is here: [[ホーム]]

---

## Introduction

This Wiki provides an overview of the **FreeRTOS (kernel only)** software package, which is derived from FreeRTOS.  
FreeRTOS is a class of RTOS designed to be small enough to run on microcontroller.  
The "FreeRTOS (Kernel only)" software package is designed to run on [Renesas](https://www.renesas.com/us/en) microcontrollers (MCUs), specifically devices from [RX](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus), [RL78](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus), and [RE](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/renesas-synergy-platform-mcus) family.  
**This Wiki focus on RX family implementation**.  
  
Although Renesas also supports FreeRTOS for [RA](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus) family, it is delivered as part of the [Flexible Software Package (FSP)](https://www.renesas.com/us/en/software-tool/flexible-software-package-fsp) and will not be covered in this Wiki.  
  
### Table of contents

1. [[About the product]]
1. [[How to use the product]]
1. [[Technical Notes of FreeRTOS Kernel]]
1. [[FAQ]]
1. [[Troubleshooting]]

### Abbreviations

This wiki uses the following abbreviations.

| Abbreviation | Meaning |
| ---- | ---- |
| AWS | Amazon Web Services |
| DPFPU | Double-precision floating-point coprocessor |
| IPL | Processor interrupt priority level |
| OSS | Open source software |
| PG feature | The project generation feature on e2 studio |
| RTOS | Real-time operating system |
| SC | [RX Smart Configurator](https://www.renesas.com/us/en/software-tool/rx-smart-configurator) |
| iot-reference-rx | FreeRTOS (with IoT libraries) |
| This product | FreeRTOS (kernel only) |
  
# FreeRTOS Related External Links(aws.com)
1. [What is FreeRTOS](https://www.freertos.org/Why-FreeRTOS/What-is-FreeRTOS)
1. [Getting Started with FreeRTOS](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-getting-started.html)
1. [FreeRTOS kernel fundamentals](https://docs.aws.amazon.com/freertos/latest/userguide/dev-guide-freertos-kernel.html)
