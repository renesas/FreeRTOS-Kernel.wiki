# Renesas/FreeRTOS-Kernel wiki

Welcome to the FreeRTOS-Kernel for Renesas wiki!

* The Japanese page is here: [ホーム](ホーム.md)

---

## Introduction

Open Source Software [FreeRTOS](https://www.freertos.org/) is a class of RTOS designed to be small enough to run on a microcontroller (MCU). It supports the following [Renesas](https://www.renesas.com/us/en) MCUs.

* [RX](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus) family
* [RL78](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus) family
* [RA](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus) family
* [RH850](https://www.renesas.com/en/products/microcontrollers-microprocessors/rh850-automotive-mcus) family

This repository manages and releases the source files for FreeRTOS for RX and RL78 family. This wiki provides information about FreeRTOS for them.

✅ **Note**:  
**The table of contents is located in the sidebar on the right side of the page.** The sidebar is displayed when the browser window is wide enough.

### Abbreviations

This wiki uses the following abbreviations.

| Abbreviation | Meaning |
| ---- | ---- |
| AWS | Amazon Web Services |
| DPFPU | Double-precision floating-point coprocessor |
| IoT-Ref | FreeRTOS (with IoT libraries) |
| IPL | Processor interrupt priority level |
| OSS | Open source software |
| PG feature | The project generation feature on e<sup>2</sup> studio |
| RTOS | Real-time operating system |
| RL78 FreeRTOS | FreeRTOS for RL78 family |
| RX FreeRTOS | FreeRTOS for RX family |
| SC | [Smart Configurator](https://www.renesas.com/us/en/software-tool/smart-configurator) |

## Support window

### Renesas support

You can access the following link for Renesas official support window.

* [Renesas Technical Support](https://www.renesas.com/en/support)
  * Support Communities
    * This is a forum where users can exchange information with each other.
    * It is recommended because it can be used conveniently by a wide range of users, from beginners to experts, from basic questions about embedded technology to high-level opinion exchange.
  * Knowledge Base
    * Frequently asked questions are posted here.
    * Please first look here for the information you need.
  * Support Tickets
    * Use this when individual support is required.
    * **Note**
      * Support through this method is limited to the [porting layer](https://github.com/renesas/FreeRTOS-Kernel/tree/master/portable/Renesas) for Renesas MCUs. This is because the FreeRTOS on which this product is based is OSS.
      * **For general technical questions regarding FreeRTOS, please use the FreeRTOS official forum below.**

### FreeRTOS.org support

You can access the following link for FreeRTOS official support window.

* [FreeRTOS.org - forums](https://forums.freertos.org/)

## External links

### FreeRTOS official

* [FreeRTOS.org](https://www.freertos.org/)
  * [What is FreeRTOS?](https://www.freertos.org/Why-FreeRTOS/What-is-FreeRTOS)
* [aws.amazon.com](https://aws.amazon.com/freertos/)
  * [Get started with FreeRTOS](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-getting-started-modular.html)

### Renesas products

* FreeRTOS (with IoT libraries): A collection of demos for IoT device development using the AWS cloud. It consists of [FreeRTOS LTS libraries](https://www.freertos.org/Documentation/03-Libraries/01-Library-overview/03-LTS-libraries/01-LTS-libraries).
  * [iot-reference-rx](https://github.com/renesas/iot-reference-rx)
  * [iot-reference-rl78](https://github.com/renesas/iot-reference-rl78)
* [rx72n-envision-kit](https://github.com/renesas/rx72n-envision-kit/wiki): A collection of demos and tips for the [RX72N Envision Kit](https://www.renesas.com/en/design-resources/boards-kits/rx72n-envision-kit) board.
* [RX Family Renesas FreeRTOS](https://www.renesas.com/en/software-tool/rx-family-renesas-freertos): An introduction page on official Renesas website.

### RTOS tutorial videos

The following videos provide an overview of fundamental RTOS concepts. Please note that some details may differ from the FreeRTOS specifications, so they should be used for reference purposes only.
In addition, the videos are available in Japanese only. If you wish to watch them in other languages, please use YouTube’s closed captioning (CC) feature.

1. [RTOSチュートリアル（1/7）：なぜRTOSは必要なのか](https://www.youtube.com/watch?v=1emOuolz4ZA) - Why Do We Need RTOS?
2. [RTOSチュートリアル（2/7）：タスク](https://www.youtube.com/watch?v=GIw7vFGxAb4) - Task
3. [RTOSチュートリアル（3/7）：ハンドラ](https://www.youtube.com/watch?v=FuYVv410cvo&t=788s) - Handler
4. [RTOSチュートリアル（4/7）：システムコール その1](https://www.youtube.com/watch?v=9DlphuPJmv8&t=40s) - System Call No.1
5. [RTOSチュートリアル（5/7）：システムコール その2](https://www.youtube.com/watch?v=G9IiFfhLxG4&t=10s) - System Call No.2
6. [RTOSチュートリアル（6/7）：構造と性能](https://www.youtube.com/watch?v=Xo4kfilMs_g) - Mechanism and Performance
7. [RTOSチュートリアル（7/7）：マルチコアとRTOS](https://www.youtube.com/watch?v=DBa25wjrVoo) - RTOS with Multi-core
