# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home) / [ホーム](ホーム) に戻る
* The Japanese page is here: [RX FreeRTOSについて](RX-FreeRTOSについて)

---

## Supported MCUs (RX FreeRTOS)

The microcontrollers supported by RX FreeRTOS and their corresponding portable layer folders are summarized in the table below. You can determine the appropriate portable layer based on the combination of the microcontroller and compiler combination.  
In the “RX MCU Group” column, 🔵 indicates microcontrollers that support the PG function, while 🔴 indicates microcontrollers that do not support the PG function. The microcontrollers that do not support the PG function are not covered by technical support through [Renesas Technical Support](Home#renesas-support) “Support Tickets”.

<table>
  <colgroup><col><col><col><col><col><col><col></colgroup>
  <tbody>
    <tr>
      <th style="text-align: center;" colspan="4">RX MCU</th>
      <th style="text-align: center;" colspan="3">Portable Layer</th>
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

## Limitation (RX FreeRTOS)

* Do not switch the stack to the USP during interrupt processing.
* Always operate in supervisor mode with respect to the processor mode.
