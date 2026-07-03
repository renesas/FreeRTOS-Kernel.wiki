# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home.md) / [ホーム](ホーム.md) に戻る
* The Japanese page is here: [FreeRTOSプロジェクトの作成方法](FreeRTOSプロジェクトの作成方法.md)

**Now under construction.**

---
## Introduction

* The procedure for creating a Renesas FreeRTOS project is outlined on this page.
* Renesas FreeRTOS is used in creating and using a FreeRTOS project in the e<sup>2</sup> studio.
  * The e<sup>2</sup> studio is an Eclipse-based integrated development environment (IDE) for Renesas microcontrollers.
  * The latest e<sup>2</sup> studio can be downloaded from the [Renesas Web site](https://www.renesas.com/en/software-tool/e-studio).

## How to create a FreeRTOS project

To create a FreeRTOS project, normally execute the following flow.

```mermaid
---
title: Flow of creating a FreeRTOS project
---
flowchart TD
    n1[Create an e2 studio project]
    n2[Add FreeRTOS]
    n3[Set up the FreeRTOS porting layers]
    n4[Set up the system timer]
    n5[Implement an application related to FreeRTOS]
    n6[Implement the user application]
    n1 --> n2
    subgraph Related to FreeRTOS
        n2 --> n3
        n3 --> n4
        n4 --> n5
    end
    n5 --> n6
```

Overview of the procedure:

* `Create an e2 studio project`: Creates a new e<sup>2</sup> studio project.
* `Add FreeRTOS`: Adds the FreeRTOS source file to the e<sup>2</sup> studio project.
* `Set up the FreeRTOS porting layers`: Sets MCU-dependent implementations (FreeRTOS porting layers) in the e<sup>2</sup> studio project.
* `Set up the system timer`: Installs and sets up the driver for the peripheral timer that is used as the FreeRTOS system timer in the e<sup>2</sup> studio project. 
  **Considering the peripheral timer you wish to use before starting these tasks**(*) can smooth the subsequent tasks.
* `Implement an application related to FreeRTOS`: Implements FreeRTOS-related application layers (FreeRTOS settings, FreeRTOS startup processing, etc.).
* `Implement the user application`: Implements the user application.

✅ **Note**

* * The requirement for the system timer is that it is capable of generating interrupts at an interval of at least 1 ms (a frequency no greater than 1 kHz).

### How to create a FreeRTOS project for RX

Details of the procedure depend on **whether the PG function of a FreeRTOS project is supported** for the given RX microcontroller. For the availability of the PG function for each microcontroller, refer to [About RX FreeRTOS](About-RX-FreeRTOS.md). 

For an RX microcontroller that is supported by the PG function of a FreeRTOS project, the e<sup>2</sup> studio and Smart Configurator automatically execute the steps from `Create an e2 studio project` to `Implement an application related to FreeRTOS`. Therefore, **just about the only thing the user has to execute is the `Implement the user application` step, thus simplifying the procedure.**

For an RX microcontroller that the PG function does not support, the steps need to be executed in order by hand from the `Create an e2 studio project` step.

For details on the procedure, refer to [How to create RX FreeRTOS project](How-to-create-RX-FreeRTOS.md).

### How to create a FreeRTOS project for RL78

The PG function of a FreeRTOS project does not support the RL78 microcontroller. Therefore, the steps need to be executed in order by hand from the `Create an e2 studio project` step. 
For the `Add FreeRTOS` step in particular, use the FreeRTOS project in the **[Blinky Demo](https://www.renesas.com/en/document/scd/rl78g14-rl78g23-freertos-blinky-demo-sample-code) that was downloaded in advance**. The porting layers of FreeRTOS for the CC-RL compiler are included in this FreeRTOS project.

For details on the required steps, refer to the following pages. Individual pages are provided because the steps differ according to the "Coding Assistant settings" functions (**Code Generator support or Smart Configurator support**) of the e<sup>2</sup> studio that can be used with the microcontroller.

* [How to create projects for a microcontroller supported by the Code Generator](How-to-create-RL78-FreeRTOS-with-Code-Generator.md)
* [How to create projects for a microcontroller supported by the Smart Configurator](How-to-create-RL78-FreeRTOS-with-Smart-Configurator.md)

Also, refer to [About RL78 FreeRTOS](About-RL78-FreeRTOS.md). A list of the microcontrollers supported by FreeRTOS for the RL78 and links to the procedures for creating projects for each MCU are posted on this page.

Note that the above Blinky Demo is supplied with the FreeRTOS projects for the [RL78/G14 Fast Prototyping Board](https://www.renesas.com/en/design-resources/boards-kits/fpb-rl78g14) (Code Generator support) and [RL78/G23-128p Fast Prototyping Board](https://www.renesas.com/en/design-resources/boards-kits/fpb-rl78g23-128p) (Smart Configurator support). Refer to them as required.