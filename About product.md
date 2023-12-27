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

## Supported device

Considering the folder names of the [source codes](https://github.com/renesas/FreeRTOS-Kernel/tree/10.4.3-rx-1.0.8/portable/Renesas), it appears that the applied sources to supported device are separated by conditions of the MCU series and CPU core.  
However, the applied actual conditions are a little more complex. The supported RX family devices are summarized in the table below.

| Classification <br>on folder names | Applied actual <br>conditions | Supported <br>device<br>(Note 1) | Non-supported <br>device<br>(Note 2) |
| ---- | ---- | ---- | ---- |
| RX100 | RX100 Series + <br>RXv1 core | RX130 | RX110<br>RX111<br>RX113<br>RX13T |
| RX200 | RX200 Series + <br>RXv1 core | - | RX210<br>RX21A<br>RX220 |
| RX600 | RX600 Series + <br>RXv1 core | - | RX610 (Not Recommended)<br>RX62N, RX621<br>RX62T, RX62G<br>RX630<br>RX63N, RX631<br>RX634<br>RX63T |
| RX600v2 | RXv2 core<br>(Note 3) | RX140<br>RX230, RX231<br>RX23W<br>RX23E-A<br>RX23E-B<br>RX24T<br>RX64M<br>RX65N, RX651<br>RX71M | RX23T<br>RX24U<br>RX65W-A |
| RX700v3_DPFPU | RXv3 core<br>(Note 3, 4) | RX26T<br>RX660<br>RX66N<br>RX66T<br>RX671<br>RX72T<br>RX72N<br>RX72M | - |

* Note 1: Supported for PG feature.
* Note 2: Non-supported for PG feature. (Although it is theoretically possible to run with customization by the user, it is not supported by the support window.)
* Note 3: MCU series are not involved in the condition.
* Note 4: DPFPU is not involved in the condition. (Optional; it is possible to switch to support DPFPU.)

## Support window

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
        * Things related to implementation about [porting layer](https://github.com/renesas/FreeRTOS-Kernel/tree/10.4.3-rx-1.0.8/portable)
      * **For general technical questions regarding FreeRTOS, please use the FreeRTOS official forum below.**.

You can access the following link for FreeRTOS official support window.

* [FreeRTOS.org: forums](https://forums.freertos.org/)
