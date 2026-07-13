# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home) / [ホーム](ホーム) に戻る
* The Japanese page is here: [Kernelの技術説明](Kernelの技術説明)

**Now under construction.**

> This page describes information for RX FreeRTOS.

---

## Portable layer

The [portable layer](https://github.com/renesas/FreeRTOS-Kernel/tree/master/portable/Renesas) is divided into multiple folders, and each folder contains codes for a specific microcontroller. Users need to choose the appropriate folder based on the characteristics of each microcontroller.  
Judging from the folder names, it appears that the folder to be chosen is determined by conditions of the MCU series and CPU core. However, microcontrollers within the same MCU series do not necessarily use the same CPU core, so the folder to be chosen cannot be determined based on this condition alone.
In practice, the appropriate folder in the portable layer should be chosen based on the implementation which supports the microcontroller’s CPU core, as well as the related hardware and software instructions. For more details, please refer to [About RX FreeRTOS](About-RX-FreeRTOS).

## Configuration

WIP

## Mechanism of multi-task

WIP

## Interrupt (xxxFromISR, interrupt level)

WIP

## Heap memory

WIP

## Critical section

WIP
