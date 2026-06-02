# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home.md) / [ホーム](ホーム.md) に戻る
* The English page is here: [About RX FreeRTOS](About-RX-FreeRTOS.md)

---

## サポートデバイス (RX FreeRTOS)

RX FreeRTOSがサポートするデバイスの一覧、および、porting層のフォルダを下表にまとめます。使用するデバイスおよびコンパイラの組み合わせに基づき、適切なポーティング層を確認できます。  
「RX MCU Group」列について、🔵はPG機能に対応しているデバイスを、🔴はPG機能に対応していないデバイスを表します。PG機能に対応していないデバイスは、[Renesas技術サポート](ホーム.md#renesas-サポート)の「サポートチケット」による技術サポート対象外です。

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
      <td colspan="7"><b>Note</b><br>*: FreeRTOSConfig.hで以下を定義することでRX700v3_DPFPUも使用できます。<br><i> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#define configUSE_TASK_DPFPU_SUPPORT 0</i></td>
    </tr>
  </tbody>
</table>

### 制限事項 (RX FreeRTOS)

* 割り込み処理中にスタックをUSPへ切り替えてはいけません。
* プロセッサモードについて、常にスーパバイザモードで使用してください。

