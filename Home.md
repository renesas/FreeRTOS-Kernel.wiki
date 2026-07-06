# Renesas/FreeRTOS-Kernel wiki

Welcome to the FreeRTOS-Kernel for Renesas wiki!

* The Japanese page is here: [ホーム](ホーム.md)

---

## Introduction

[FreeRTOS](https://www.freertos.org/) is a type of RTOS designed to be small enough to run on microcontrollers. It is open-source software and supports certain [Renesas](https://www.renesas.com/en) microcontrollers of the following families.

* [RX Family](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus)
* [RL78 Family](https://www.renesas.com/en/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus)
* [RA Family](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus)
* [RH850 Family](https://www.renesas.com/en/products/microcontrollers-microprocessors/rh850-automotive-mcus)

The source files of FreeRTOS for the RX and RL78 families are controlled and released in the repository. Information regarding the FreeRTOS for the RX and RL78 families is explained in this wiki.

✅ **Note**:  
**For the table of contents, look at the side bar on the right side of the window. **The side bar will be seen when the browser window is sufficiently wide.

### Abbreviations

The following abbreviations are used in this wiki.

| Abbreviation | Meaning |
| ---- | ---- |
| AWS | Amazon Web Services |
| CG | [Code Generator](https://www.renesas.com/en/software-tool/code-generator-plug) |
| DPFPU | Double-precision floating point coprocessor |
| IoT-Ref | FreeRTOS (with IoT libraries) |
| IPL | Processor interrupt priority level |
| OSS | Open-source software |
| PG function | Project generation function for the e<sup>2</sup> studio |
| RTOS | Real-time operating system |
| RL78 FreeRTOS | FreeRTOS for the RL78 family |
| RX FreeRTOS | FreeRTOS for the RX family |
| SC | [Smart Configurator](https://www.renesas.com/en/software-tool/smart-configurator) |

## Contact Point for Support

### Renesas Support

The official contact point for support from Renesas is accessible through the link below.

* [Technical Support](https://www.renesas.com/en/support)
  * Support Communities
    * Forums for exchanging information between users
    * These are recommended because they can conveniently be used by a wide range of users, from beginners to experts, for anything from asking basic questions about embedded technology to exchanging high-level opinions.
  * Knowledge Base
    * Frequently asked questions and responses are posted here.
    * Start by searching here for things you want to know.
  * Support Tickets
    * Use tickets if you need individual support.
    * **Caution**
      * The targets for support by this method are limited to **[porting layers](https://github.com/renesas/FreeRTOS-Kernel/tree/master/portable/Renesas) for Renesas microcontrollers**. This is because the FreeRTOS that underlies this product is open-source software.
      * **You can ask general technical questions related to FreeRTOS in the following FreeRTOS forums.**

### FreeRTOS.org Support

Official FreeRTOS forums are accessible through the link below.

* [FreeRTOS.org - forums](https://forums.freertos.org/)

## External Links

### Official Web Sites of FreeRTOS

* [FreeRTOS.org](https://www.freertos.org/)
  * [What is FreeRTOS?](https://www.freertos.org/Why-FreeRTOS/What-is-FreeRTOS)
* [aws.amazon.com](https://aws.amazon.com/freertos/)
  * [Get started with FreeRTOS](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-getting-started-modular.html)

### Renesas Products

* FreeRTOS (with IoT libraries): This demo application is for developing IoT devices that use the AWS cloud. It is composed of the [FreeRTOS LTS libraries](https://www.freertos.org/Documentation/03-Libraries/01-Library-overview/03-LTS-libraries/01-LTS-libraries) (LTS： Long-term support).
  * [iot-reference-rx](https://github.com/renesas/iot-reference-rx)
  * [iot-reference-rl78](https://github.com/renesas/iot-reference-rl78)
* [rx72n-envision-kit](https://github.com/renesas/rx72n-envision-kit/wiki): Wiki for providing demos and tips related to the [RX72N Envision Kit](https://www.renesas.com/en/design-resources/boards-kits/rx72n-envision-kit)
* [RX Family Renesas FreeRTOS](https://www.renesas.com/en/software-tool/rx-family-renesas-freertos): Introduction page on the official Web site of Renesas

### Tutorial Videos on Realtime Operating Systems

The following videos cover some basic concepts of an RTOS in general. Note that these videos are only for use as references because the details may differ from the FreeRTOS specifications. The videos are only available in Japanese. If you wish to watch them in another language, use the closed captioning (CC) function of YouTube.

1. [RTOS Tutorial (1/7): Why is RTOS necessary?](https://www.youtube.com/watch?v=1emOuolz4ZA)
2. [RTOS Tutorial (2/7): Tasks](https://www.youtube.com/watch?v=GIw7vFGxAb4)
3. [RTOS Tutorial (3/7): Handlers](https://www.youtube.com/watch?v=FuYVv410cvo&t=788s)
4. [RTOS Tutorial (4/7): System calls (1)](https://www.youtube.com/watch?v=9DlphuPJmv8&t=40s)
5. [RTOS Tutorial (5/7): System calls (2)](https://www.youtube.com/watch?v=G9IiFfhLxG4&t=10s)
6. [RTOS Tutorial (6/7): Structure and performance](https://www.youtube.com/watch?v=Xo4kfilMs_g)
7. [RTOS Tutorial (7/7): Multiple-core device and RTOS](https://www.youtube.com/watch?v=DBa25wjrVoo)
