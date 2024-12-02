# Renesas/FreeRTOS-Kernel wiki

* Return to [[Home]] / [[ホーム]] に戻る
* The Japanese page is here: [[製品について]]

**Now under construction.**

---

## About this product

### About FreeRTOS

### Relationship between FreeRTOS and this product

### Related products

#### About iot-reference-rx

* [iot-reference-rx wiki](https://github.com/renesas/iot-reference-rx/wiki/Home_Eng)

## Supported device

[Source codes in the porting layer](https://github.com/renesas/FreeRTOS-Kernel/tree/10.4.3-rx-1.0.10/portable/Renesas) is divided into multiple folders, and each folder contains codes for a specific device. Users need to choose the appropriate folder based on the characteristics of each device.  
Judging from the folder names, it appears that the applied folder is determined by conditions of the MCU series and CPU core. However, the applied actual conditions don't always match this.  

The folder that should be chosen for each RX family device is shown in the table below. The Renesas support window "Submit a Ticket" (see [Renesas Support](#renesas-support)) only supports devices in the "Supported device" column in this table.  

| Folder name | Applied actual <br>conditions | Supported <br>device<br>(Note 1) | Non-supported <br>device<br>(Note 2) |
| ---- | ---- | ---- | ---- |
| RX100 | RX100 Series + <br>RXv1 core | RX130 | RX110<br>RX111<br>RX113<br>RX13T |
| RX200 | RX200 Series + <br>RXv1 core | - | RX210<br>RX21A<br>RX220 |
| RX600 | RX600 Series + <br>RXv1 core | - | RX610 (Not Recommended)<br>RX621<br>RX62G<br>RX62N<br>RX62T<br>RX630<br>RX631<br>RX634<br>RX63N<br>RX63T |
| RX600v2 | RXv2 core<br>(Note 3) | RX140<br>RX230<br>RX231<br>RX23E-A<br>RX23E-B<br>RX23W<br>RX24T<br>RX260<br>RX261<br>RX26T<br>RX64M<br>RX651<br>RX65N<br>RX660<br>RX66T<br>RX71M<br>RX72T | RX23T<br>RX24U<br>RX65W-A |
| RX700v3_DPFPU | RXv3 core<br>(Note 3, 4) | RX66N<br>RX671<br>RX72M<br>RX72N | - |

* Note 1: Supported for PG feature.
* Note 2: Non-supported for PG feature. (Although it is theoretically possible to run FreeRTOS with creating a project manually by the user, Renesas support window "Submit a Ticket" doesn't support that.)
* Note 3: MCU series are not involved in the condition.
* Note 4: DPFPU is not involved in the condition. (Optional; it is possible to switch to support DPFPU.)

## Limitation

* When you use a GCC compiler, don't enable to the DPFPU because the context save/restore for DPFPU-related registers is not supported.

## Related documents and web pages

* [RX Family Renesas FreeRTOS](https://www.renesas.com/software-tool/rx-family-renesas-freertos) (Renesas web page)
* [rx72n-envision-kit](https://github.com/renesas/rx72n-envision-kit/wiki#%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%83%99%E3%83%BC%E3%82%B9freertoskernel-only)

## Support window

### Renesas support

You can access the following link for Renesas official support window.

* [Renesas official support window](https://en-support.renesas.com/dashboard)
  * Communities (Renesas Engineering Community)
    * This is a forum where users can exchange information with each other.
    * It is highly recommended because it can be used conveniently by a wide range of users, from beginners to experts, from basic questions about embedded technology to high-level opinion exchange.
  * FAQ's
    * Frequently asked questions are posted on the website.
    * First, please search for the information you want here.
  * Submit a Ticket
    * Answered by Renesas employees.
    * Please use this if you cannot find a solution using the Communities and FAQ's.
    * **Note**
      * Because the FreeRTOS, which is the basis of this product, is OSS, **supported contents at this window is limited to the following related to Renesas**. Sorry.
        * Things related to Renesas MCU
        * Things related to implementation about [porting layer](https://github.com/renesas/FreeRTOS-Kernel/tree/10.4.3-rx-1.0.10/portable)
      * **For general technical questions regarding FreeRTOS, please use the FreeRTOS official forum below.**.

### FreeRTOS.org support

You can access the following link for FreeRTOS official support window.

* [FreeRTOS.org - forums](https://forums.freertos.org/)
