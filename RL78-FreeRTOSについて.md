# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home.md) / [ホーム](ホーム.md) に戻る
* The English page is here: [About RL78 FreeRTOS](About-RL78-FreeRTOS.md)

---

## サポートMCU (RL78 FreeRTOS)

RL78 FreeRTOSがサポートするMCUの一覧、および、選択すべきporting層のフォルダを下表にまとめます。また、各MCUのBSP SISモジュール対応状況、および、プロジェクト作成方法へのリンクも表中に示します。  
「RL78 MCU Group」列について、RAM ⚠️xx KB以上を搭載しているMCUを掲載しています。そのうち、🔵は動作確認済みのMCUを、🔴は動作未確認のMCUを表します。動作未確認のMCUは、[Renesas技術サポート](ホーム.md#renesas-サポート)の「サポートチケット」による技術サポート対象外です。

<table>
  <colgroup><col><col><col><col><col></colgroup>
  <tbody>
    <tr>
      <th style="text-align: center;" colspan="2">RL78 MCU</th>
      <th style="text-align: center;">Porting Layer</th>
      <th style="text-align: center;" rowspan="2">BSP SIS対応</th>
      <th style="text-align: center;" rowspan="2">プロジェクト作成方法</th>
    </tr>
    <tr>
      <th style="text-align: center;">MCU Group</th>
      <th style="text-align: center;">CPU Core Type</th>
      <th style="text-align: center;">CC-RL コンパイラ</th>
    </tr>
    <tr>
      <td style="text-align: left;">
        🔴XXX<br>
        🔵YYY
      </td>
      <td style="text-align: center;">RL78-S1</td>
      <td style="text-align: center;" rowspan="4">Renesas/RL78</td>
      <td style="text-align: center;">No</td>
      <td style="text-align: center;" rowspan="3"><a href="RL78-FreeRTOSの作成方法-BSP-SIS非対応版.md">BSP SIS非対応版</a></td>
    </tr>
    <tr>
      <td style="text-align: left;">
        🔴XXX<br>
        🔵YYY
      </td>
      <td style="text-align: center;">RL78-S2</td>
      <td style="text-align: center;">No</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        🔴XXX<br>🔵YYY<br>
        🔵RL78/G14
      </td>
      <td style="text-align: center;" rowspan="2">RL78-S3</td>
      <td style="text-align: center;">No</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        🔴XXX<br>🔵YYY<br>
        🔵RL78/G23<br>🔵RL78/G24
      </td>
      <td style="text-align: center;">Yes</td>
      <td style="text-align: center;"><a href="RL78-FreeRTOSの作成方法-BSP-SIS対応版.md">BSP SIS対応版</a></td>
    </tr>
  </tbody>
</table>

## 制限事項 (RL78 FreeRTOS)

* レジスタ・バンク（RL78 MCUの汎用レジスタに割り当てられたメモリ空間）の切り替えに対応していません。
* 割り込みネスト（[interrupt nesting](https://www.freertos.org/Documentation/02-Kernel/03-Supported-devices/02-Customization)）に対応していません。
* タスクスイッチ要求はソフトウェア割り込みによって実現されているため、**タスクスイッチ処理はタスクスイッチ要求後に即座に実行される仕様**です。そのため、ユーザーアプリケーションでは以下の制限があります。
  * ISR 内では、ISR の最後の処理でタスクスイッチを要求（`portYIELD_FROM_ISR` マクロを実行）してください。  
    この仕様制限の詳細は、GitHub の[Issue チケット#21](https://github.com/renesas/FreeRTOS-Kernel/issues/21#issuecomment-3684712111)を参照してください。
  * クリティカルセクション内でタスクスイッチを要求しないでください。
* CC-RL コンパイラにて **`near` ポインタを 4 バイト整数として扱う場合**のユーザーアプリケーション実装に注意してください。  
  例えば、 `void *` 型の引数は常に `near` ポインタですので、 `xTaskCreate()` では以下の現象が発生します。
  * 現象: `xTaskCreate()` 側の `pvParameters` 引数に指定した値は、タスクエントリ関数側の `pvParameters` 引数をタスク内で 4 バイト整数にキャストした値と一致しません。
  * 原因: CC-RL コンパイラにおけるメモリ配置の仕様に基づき、
    * FreeRTOS API の引数は `__far` キーワードで明示的に指定されていないので、`void*` 型の引数は常に `near` ポインタ（2 byte）として扱われます。
    * near ポインタのサイズを 2 byte から 4 byte に拡張すると、下位から 3 byte 目は `0x0f` になります。
    * 仕様の詳細は[CC-RL コンパイラのユーザーズマニュアル](https://www.renesas.com/document/mat/cc-rl-compiler-users-manual) の以下の項目を参照してください。
      * 「near，far との関係」章
      * 「データの内部表現と領域」章
      * 「メモリ配置領域指定（__near/__far）」項
  * 対策: タスク内で、`pvParameters` 引数の値を 「2 バイト整数 (int 型)」→「4 バイト整数 (long 型)」の順に、段階的にキャストしてください。

      ```C
      void main (void)
      {
          void* parameter = 0x0;
          // The void* type arguments of FreeRTOS APIs (e.g. xTaskCreate's pvParameters) are always near pointers.
          xReturned = xTaskCreate(vTaskA, "TaskA", stackSize, 
                                  parameter, // The parameter is a near pointer
                                  priority, &xHandle);
          ...
      }

      void vTaskA(void * pvParameters)
      {
          // NG: Because the val is casted from a near pointer to a long type,
          //     its value is 0xf0000 instead of 0x0
          // long val = (long)pvParameters;

          // OK: Cast in stages: near pointer (2 bytes) → int type (2 bytes) → long type (4 bytes)
          int val_int = (int)pvParameters;
          long val = (long)val_int;    // val = 0x0
          ...
      }
      ```
