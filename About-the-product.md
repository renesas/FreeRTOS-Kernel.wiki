# Renesas/FreeRTOS-Kernel wiki

* Return to [[Home]] / [[ホーム]] に戻る
* The Japanese page is here: [[製品について]]

---

## RX FreeRTOS

### Supported device (RX FreeRTOS)

The devices that run on RX FreeRTOS, along with the corresponding porting layer folders to be chosen, are summarized in the table below.  
Devices shown in gray in the “RX MCU Group” column do not support the PG feature. In addition, devices that do not support the PG feature are outside the scope of customer support provided through the Renesas support window "Submit a Ticket" (see [Renesas Support](#renesas-support)).

<table>
  <colgroup><col><col><col><col><col><col><col></colgroup>
  <tbody>
    <tr>
      <th style="text-align: center;" rowspan="2">RX MCU Group</th>
      <th style="text-align: center;" rowspan="2">CPU Core Type</th>
      <th style="text-align: center;" rowspan="2">FPU (Single Precision)</th>
      <th style="text-align: center;" rowspan="2">FPU (Double Precision)</th>
      <th style="text-align: center;" colspan="3">Porting Layer</th>
    </tr>
    <tr>
      <th style="text-align: center;">CCRX</th>
      <th style="text-align: center;">GCC</th>
      <th style="text-align: center;">ICCRX</th>
    </tr>
    <tr>
      <td style="text-align: left;">
        <ul>
          <li>RX130</li>
          <span style="color:lightgray;"><li>RX110</Li><li>RX111</Li><li>RX113</Li><li>RX13T</Li></span>
        </ul>
      </td>
      <td style="text-align: center;" rowspan="3">RXv1</td>
      <td style="text-align: center;" rowspan="3">No</td>
      <td style="text-align: center;" rowspan="3">No</td>
      <td style="text-align: center;">Renesas/RX00</td>
      <td style="text-align: center;" rowspan="2">GCC/RX100</td>
      <td style="text-align: center;" rowspan="2">IAR/RX100</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        <ul>
          <span style="color:lightgray;"><li>RX210</li><li>RX21A</li><li>RX220</li></span>
        </ul>
      </td>
      <td style="text-align: center;">Renesas/RX200</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        <ul>
          <span style="color:lightgray;"><li>RX610</li><li>RX621</li><li>RX62G</li><li>RX62N</li><li>RX62T</li><li>RX630</li><li>RX631</li><li>RX634</li><li>RX63N</li><li>RX63T</li></span>
        </ul>
      </td>
      <td style="text-align: center;">Renesas/RX600</td>
      <td style="text-align: center;">GCC/RX600</td>
      <td style="text-align: center;">IAR/RX600</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        <ul>
          <li>RX140</li><li>RX230, RX231</li><li>RX23E-A</li><li>RX23E-B</li><li>RX23W</li><li>RX24T</li><li>RX64M</li><li>RX651, RX65N</li><li>RX71M</li>
          <span style="color:lightgray;"><li>RX23T</li><li>RX24U</li><li>RX65W-A</li></span>
        </ul>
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
        <ul>
           <li>RX260</li><li>RX261</li><li>RX26T</li><li>RX66T</li><li>RX660</li><li>RX72T</li>
        </ul>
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
        <ul><li>RX66N</li><li>RX671</li><li>RX72M</li><li>RX72N</li>
        </ul>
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
* When you use a GCC compiler, don't enable to the DPFPU because the context save/restore for DPFPU-related registers is not supported.

## Related products and web pages

* [iot-reference-rx](https://github.com/renesas/iot-reference-rx): A collection of demos for IoT device development using the AWS cloud. It consists of [FreeRTOS LTS  libraries](https://www.freertos.org/Documentation/03-Libraries/01-Library-overview/03-LTS-libraries/01-LTS-libraries). For more details, please refer to the its [wiki](https://github.com/renesas/iot-reference-rx/wiki/Home_Eng).
* [rx72n-envision-kit](https://github.com/renesas/rx72n-envision-kit/wiki#%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%83%99%E3%83%BC%E3%82%B9freertoskernel-only): A collection of demos and tips for the [RX72N Envision Kit](https://www.renesas.com/en/design-resources/boards-kits/rx72n-envision-kit) board.
* [RX Family Renesas FreeRTOS](https://www.renesas.com/en/software-tool/rx-family-renesas-freertos): An introduction page on official Renesas website.

## RTOS tutorial videos

The following videos provide an overview of fundamental RTOS concepts. Please note that some details may differ from the FreeRTOS specifications, so they should be used for reference purposes only.
In addition, the videos are available in Japanese only. If you wish to watch them in other languages, please use YouTube’s closed captioning (CC) feature.

1. [RTOSチュートリアル（1/7）：なぜRTOSは必要なのか](https://www.youtube.com/watch?v=1emOuolz4ZA) - Why Do We Need RTOS?
2. [RTOSチュートリアル（2/7）：タスク](https://www.youtube.com/watch?v=GIw7vFGxAb4) - Task
3. [RTOSチュートリアル（3/7）：ハンドラ ](https://www.youtube.com/watch?v=FuYVv410cvo&t=788s) - Handler
4. [RTOSチュートリアル（4/7）：システムコール その1](https://www.youtube.com/watch?v=9DlphuPJmv8&t=40s) - System Call No.1
5. [RTOSチュートリアル（5/7）：システムコール その2](https://www.youtube.com/watch?v=G9IiFfhLxG4&t=10s) - System Call No.2
6. [RTOSチュートリアル（6/7）：構造と性能](https://www.youtube.com/watch?v=Xo4kfilMs_g) - Mechanism and Performance
7. [RTOSチュートリアル（7/7）：マルチコアとRTOS](https://www.youtube.com/watch?v=DBa25wjrVoo) - RTOS with Multi-core

## Support window

### Renesas support

You can access the following link for Renesas official support window.

* [Renesas official support window](https://en-support.renesas.com/dashboard)
  * Communities (Renesas Engineering Community)
    * This is a forum where users can exchange information with each other.
    * It is recommended because it can be used conveniently by a wide range of users, from beginners to experts, from basic questions about embedded technology to high-level opinion exchange.
  * Knowledge Base
    * Frequently asked questions are posted on the website.
    * First, please search for the information you want here.
  * Submit a Ticket
    * Answered by Renesas employees.
    * Please use this if you cannot find a solution using the Communities and FAQ's.
    * **Note**
      * Because the FreeRTOS, which is the basis of this product, is OSS, **supported contents at this window is limited to the following related to Renesas**. Sorry.
        * Things related to Renesas MCU
        * Things related to implementation about [porting layer](https://github.com/renesas/FreeRTOS-Kernel/tree/master/portable/Renesas)
      * **For general technical questions regarding FreeRTOS, please use the FreeRTOS official forum below.**.

### FreeRTOS.org support

You can access the following link for FreeRTOS official support window.

* [FreeRTOS.org - forums](https://forums.freertos.org/)
