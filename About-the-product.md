# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home.md) / [ホーム](ホーム.md) に戻る
* The Japanese page is here: [製品について](製品について.md)

---

## RX FreeRTOS

### Supported device (RX FreeRTOS)

The devices supported by RX FreeRTOS and their corresponding porting layer folders are summarized in the table below. You can determine the appropriate porting layer based on the combination of the device and compiler combination.  
In the “RX MCU Group” column, 🔵 indicates devices that support the PG feature, while 🔴 indicates devices that do not support the PG feature. The devices that do not support the PG feature are not covered by technical support through Renesas Technical Support “Support Tickets” (see [Renesas Support](#renesas-support)).

<table>
  <colgroup><col><col><col><col><col><col><col></colgroup>
  <tbody>
    <tr>
      <th style="text-align: center;" colspan="4">RX Device</th>
      <th style="text-align: center;" colspan="3">Porting Layer</th>
    </tr>
    <tr>
      <th style="text-align: center;">MCU Group</th>
      <th style="text-align: center;">CPU Core Type</th>
      <th style="text-align: center;">FPU (Single Precision)</th>
      <th style="text-align: center;">FPU (Double Precision)</th>
      <th style="text-align: center;">CCRX</th>
      <th style="text-align: center;">GCC</th>
      <th style="text-align: center;">ICCRX</th>
    </tr>
    <tr>
      <td style="text-align: left;">
        🔵RX130<br>
        🔴RX110<br>🔴RX111<br>🔴RX113<br>🔴RX13T
      </td>
      <td style="text-align: center;" rowspan="3">RXv1</td>
      <td style="text-align: center;" rowspan="3">No</td>
      <td style="text-align: center;" rowspan="3">No</td>
      <td style="text-align: center;">Renesas/RX100</td>
      <td style="text-align: center;" rowspan="2">GCC/RX100</td>
      <td style="text-align: center;" rowspan="2">IAR/RX100</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        🔴RX210<br>🔴RX21A<br>🔴RX220
      </td>
      <td style="text-align: center;">Renesas/RX200</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        🔴RX610<br>🔴RX621<br>🔴RX62G<br>🔴RX62N<br>🔴RX62T<br>🔴RX630<br>🔴RX631<br>🔴RX634<br>🔴RX63N<br>🔴RX63T
      </td>
      <td style="text-align: center;">Renesas/RX600</td>
      <td style="text-align: center;">GCC/RX600</td>
      <td style="text-align: center;">IAR/RX600</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        🔵RX140<br>🔵RX14T<br>🔵RX230, RX231<br>🔵RX23E-A<br>🔵RX23E-B<br>🔵RX23W<br>🔵RX24T<br>🔵RX64M<br>🔵RX651, RX65N<br>🔵RX71M<br>
        🔴RX23T<br>🔴RX24U<br>🔴RX65W-A
      </td>
      <td style="text-align: center;">RXv2</td>
      <td style="text-align: center;">Yes</td>
      <td style="text-align: center;">No</td>
      <td style="text-align: center;">Renesas/RX600v2</td>
      <td style="text-align: center;">GCC/RX600v2</td>
      <td style="text-align: center;">IAR/RXv2</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        🔵RX260<br>🔵RX261<br>🔵RX26T<br>🔵RX66T<br>🔵RX660<br>🔵RX72T
      </td>
      <td style="text-align: center;" rowspan="2">RXv3</td>
      <td style="text-align: center;">Yes</td>
      <td style="text-align: center;">No</td>
      <td style="text-align: center;">Renesas/RX600v2 (*)</td>
      <td style="text-align: center;">GCC/RX600v2 (*)</td>
      <td style="text-align: center;">IAR/RXv2 (*)</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        🔵RX66N<br>🔵RX671<br>🔵RX72M<br>🔵RX72N
      </td>
      <td style="text-align: center;">Yes</td>
      <td style="text-align: center;">Yes</td>
      <td style="text-align: center;">Renesas/RX700v3_DPFPU</td>
      <td style="text-align: center;">GCC/RX700v3_DPFPU</td>
      <td style="text-align: center;">IAR/RX700v3_DPFPU</td>
    </tr>
    <tr>
      <td colspan="7"><b>Note</b><br>*: RX700v3_DPFPU ports are also available with the following definition in FreeRTOSConfig.h.<br><i> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#define configUSE_TASK_DPFPU_SUPPORT 0</i></td>
    </tr>
  </tbody>
</table>

### Limitation (RX FreeRTOS)

* Do not switch the stack to the USP during interrupt processing.
* Always operate in supervisor mode with respect to the processor mode.

## Related products and web pages

* [iot-reference-rx](https://github.com/renesas/iot-reference-rx): A collection of demos for IoT device development using the AWS cloud. It consists of [FreeRTOS LTS  libraries](https://www.freertos.org/Documentation/03-Libraries/01-Library-overview/03-LTS-libraries/01-LTS-libraries). For more details, please refer to the its [wiki](https://github.com/renesas/iot-reference-rx/wiki/Home_Eng).
* [rx72n-envision-kit](https://github.com/renesas/rx72n-envision-kit/wiki): A collection of demos and tips for the [RX72N Envision Kit](https://www.renesas.com/en/design-resources/boards-kits/rx72n-envision-kit) board.
* [RX Family Renesas FreeRTOS](https://www.renesas.com/en/software-tool/rx-family-renesas-freertos): An introduction page on official Renesas website.

## RTOS tutorial videos

The following videos provide an overview of fundamental RTOS concepts. Please note that some details may differ from the FreeRTOS specifications, so they should be used for reference purposes only.
In addition, the videos are available in Japanese only. If you wish to watch them in other languages, please use YouTube’s closed captioning (CC) feature.

1. [RTOSチュートリアル（1/7）：なぜRTOSは必要なのか](https://www.youtube.com/watch?v=1emOuolz4ZA) - Why Do We Need RTOS?
2. [RTOSチュートリアル（2/7）：タスク](https://www.youtube.com/watch?v=GIw7vFGxAb4) - Task
3. [RTOSチュートリアル（3/7）：ハンドラ](https://www.youtube.com/watch?v=FuYVv410cvo&t=788s) - Handler
4. [RTOSチュートリアル（4/7）：システムコール その1](https://www.youtube.com/watch?v=9DlphuPJmv8&t=40s) - System Call No.1
5. [RTOSチュートリアル（5/7）：システムコール その2](https://www.youtube.com/watch?v=G9IiFfhLxG4&t=10s) - System Call No.2
6. [RTOSチュートリアル（6/7）：構造と性能](https://www.youtube.com/watch?v=Xo4kfilMs_g) - Mechanism and Performance
7. [RTOSチュートリアル（7/7）：マルチコアとRTOS](https://www.youtube.com/watch?v=DBa25wjrVoo) - RTOS with Multi-core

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
