# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home) / [ホーム](ホーム) に戻る
* The English page is here: [How to create RL78 FreeRTOS project (with Code Generator)](How-to-create-RL78-FreeRTOS-with-Code-Generator)

***

## Code Generator対応MCUのプロジェクト作成方法

このページでは、Code Generatorに対応したRL78 MCU向けのFreeRTOSプロジェクト作成手順を説明します。

### 手順の環境

以降の作成手順では、以下の環境のプロジェクトを例示します。

#### 開発環境

| 項目 | ツール名 (バージョン) |
| ---- | ---- |
| ボード | [RL78/G13 (R5F100LE) Target Board](https://www.renesas.com/design-resources/boards-kits/qb-r5f100le-tb) |
| IDE | e<sup>2</sup> studio (2026-04.2) |
| コンパイラ | CC-RL (V1.16.00) |
| ハードウェア デバッグ設定 | E2 Lite（オンチップ・デバッグ機能を使用） |

#### 動作環境

| 項目 | 仕様 |
| ---- | ---- |
| メイン・システム・クロック | <ul><li>高速オンチップ・オシレータ</li><li>周波数: 32 MHz</li></ul> |
| FreeRTOS | V11.1.0<br>([Blinkyデモ](https://www.renesas.com/ja/document/scd/rl78g14-rl78g23-freertos-blinky-demo-sample-code) (R20AN0819JJ0100) から入手) |
| システムタイマ | <ul><li>12ビット・インターバル・タイマ（IT）<ul><li>クロックソース: f<sub>IL</sub> 15 kHz</li></ul></li><li>RTOS tick周波数: 1 tick/ ms</li></ul> |
| [FreeRTOS メモリ割り当て実装](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/01-Memory-management) | heap_4 |
| ユーザーアプリケーション | <ul><li>Blinkyデモを流用<ul><li>1 秒間隔でLED1 を点滅</li><li>2 秒間隔でLED2 を点滅</li></ul></li></ul> |

✅ **Note**:

* CC-RL向けPortable層を含むFreeRTOSはBlinkyデモに同梱されています。プロジェクト作成前にこれを**ダウンロードしてください**。
* 上表で言及のない動作環境項目は、Blinkyデモの仕様に従います。
* ユーザーのシステム要件に合わせて動作環境をカスタマイズしてください。
* RL78/G13のMCUや周辺機能の詳細は、[RL78/G13 ハードウェアマニュアル](https://www.renesas.com/ja/document/man/rl78g13-users-manual-hardware)を参照してください。

### 作成手順

1. **Bare-metalプロジェクト作成**

   1. e<sup>2</sup> studioを起動後、`ファイル`メニュー - `新規` - `Renesas C/C++ Project` - `Renesas RL78`を実行し、新規プロジェクト作成ウィザードを開いてください。

   1. `Renesas CC-RL C/C++ Executable Project` - `<プロジェクト名>`入力の後、使用する`ターゲット・デバイス`を選択してください。RL78/G13 Target Boardを使用する場合、`Target Board`は専用設定が用意されていないため`Custom`を選択し、`ターゲット・デバイス`に`R5F100LE`を指定します。  
      その後、`次へ`を実行してください。  
      <a href="data/images/rl78g13_new_project_board_device_selection_ja.png" target="_blank"><img src="data/images/rl78g13_new_project_board_device_selection_ja.png" height="240px"></a>

   1. `Use 周辺コード生成`にチェック - `終了`を実行してください。  
      <a href="data/images/rl78g13_new_project_peripheral_cg_selection_ja.png" target="_blank"><img src="data/images/rl78g13_new_project_peripheral_cg_selection_ja.png" height="240px"></a>

      ✅ **Note**:  
      Smart Configuratorに対応していないRL78 MCUは、コード生成のみを管理するCode Generator（**周辺コード生成**機能）を使用します。

   1. C言語規格をC99に変更します。  
      `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `言語` - `Cソース・ファイルの言語規格`を`C99言語規格`に変更してください。

1. **FreeRTOS追加**

   1. CC-RL向けFreeRTOSカーネルをユーザーのBare-metalプロジェクトに追加します。  
      Blinkyデモに同梱されたFreeRTOSカーネルのディレクトリをプロジェクトにコピーしてください。
      * From [Blinkyデモ]: `r20an0819xx0100-rl78/RL78/rl78g14_fpb_blinky/src/kernel`
      * To [ユーザープロジェクト]: `<プロジェクト名>/src/kernel`

   1. FreeRTOSのExamplesをビルド対象から外します。  
      `プロジェクト・エクスプローラー`内の`<プロジェクト名>/src/kernel/examples`フォルダを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`のチェックを付けてください。

   1. FreeRTOSの共通部のインクルードパスを設定します。  
      `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
       * `"${workspace_loc:/${ProjName}/src/kernel/include}"`

1. **FreeRTOS Portable層の設定**

   1. CC-RL向けPortable層とメモリ管理機能のみをビルド対象に設定します。

      1. 操作簡略化のために、最初にすべてのPortable層をビルド対象外にします。  
         `プロジェクト・エクスプローラー`内の`<プロジェクト名>/src/kernel/portable`フォルダを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`のチェックを付けてください。

      1. CC-RL向けPortable層をビルド対象に戻します。  
         `プロジェクト・エクスプローラー`内の`<プロジェクト名>/src/kernel/portable/Renesas/RL78`フォルダを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`の**チェックを外してください**。

      1. メモリ管理機能（heap_4.c）をビルド対象に戻します。  
         `プロジェクト・エクスプローラー`内の`<プロジェクト名>/src/kernel/portable/MemMang`フォルダを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`の**チェックを外してください**。  
         次に、`<プロジェクト名>/src/kernel/portable/MemMang`フォルダ配下の以下ファイルを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`の**チェックを付けてください**。
         * heap_1.c
         * heap_2.c
         * heap_3.c
         * heap_5.c

         ✅ **Note**:  
         複数ファイルに対してビルド除外操作を実行できないので、各ファイルごとにビルド除外してください。

      1. 正しく設定できている場合、`プロジェクト・エクスプローラー`内のPortable層は下図のようになります。  
         <a href="data/images/rl78_porting_layer_settings_ja.png" target="_blank"><img src="data/images/rl78_porting_layer_settings_ja.png" height="240px"></a>

   1. CC-RL向けPortable層のインクルードパスを設定します。  
      `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
       * `"${workspace_loc:/${ProjName}/src/kernel/portable/Renesas/RL78}"`

   1. ソフトウェア割り込み（`BRK`命令実行によって発生するベクタ割り込み）の割り込みハンドラを確認します。  
      `<プロジェクト名>/src/kernel/portable/Renesas/RL78/portasm.asm`内の`_vPortYield`のベクタテーブル番号が`0x7E`であることを確認してください。（RL78/G13とRL78/G14のソフトウェア割り込みのベクタテーブル番号は両方とも`0x7E`ですので、Blinkyデモからコピーしたportasm.asm の場合は変更不要です。）  

      ```C
      ;   /* brk */
          _vPortYield     .VECTOR 0x7E
      ```

      ✅ **Note**:  
      他のMCUを使用する場合は、ソフトウェア割り込みのベクタテーブル番号をハードウェアマニュアルで確認し、必要に応じて変更してください。  

1. **システムタイマ設定**

   本手順で例示するシステムタイマの仕様は[動作環境](#動作環境)を参照してください。

   1. 周辺コード生成を利用して、システムタイマ設定に関連するハードウェアを事前設定します。

      ✅ **Note**:  
      本来、**ハードウェア設定はシステムタイマ設定から独立して行われるべき手順**ですが、便宜上、システムタイマ設定の一部として説明します。

      1. 周辺I/Oリダイレクト機能を設定します。  
         `プロジェクト・エクスプローラー`内の`コード生成` - `周辺機能` - `クロック生成器`をダブルクリックし、`端子割り当て設定`タブを開きます。  
         ユーザーのシステム要件に応じて、周辺I/Oリダイレクション・レジスタ（PIOR）を設定し、`確定する`を実行してください。  
         <a href="data/images/rl78g13_pin_settings_pior_ja.png" target="_blank"><img src="data/images/rl78g13_pin_settings_pior_ja.png" height="240px"></a>

      1. システムタイマに使用する周辺タイマのクロックソースを設定します。  
         `プロジェクト・エクスプローラー`内の`コード生成` - `周辺機能` - `クロック生成器`をダブルクリックし、`クロック設定`タブを開きます。  
         メイン・システム・クロックや周辺タイマに供給するクロックの周波数や関連事項を設定します。具体的には、`高速オンチップ・オシレータ`の`周波数`を`32`MHzに、`RTC、インターバル・タイマ`の動作クロックを`15 (fIL)`kHzに設定してください。  
         <a href="data/images/rl78g13_clock_settings_main_clock_ja.png" target="_blank"><img src="data/images/rl78g13_clock_settings_main_clock_ja.png"></a>
         <a href="data/images/rl78g13_clock_settings_clock_source_ja.png" target="_blank"><img src="data/images/rl78g13_clock_settings_clock_source_ja.png" height="240px"></a>

   1. 周辺コード生成を利用して、システムタイマに使用する周辺タイマのドライバを導入します。  

      1. `プロジェクト・エクスプローラー`内の`コード生成` - `周辺機能` - `12ビット・インターバル・タイマ`をダブルクリックします。

      1. `インターバル・タイマ動作設定`に対して`使用する`を選択し、有効化します。  
         `インターバル時間`を`1` `ms`に設定してください。  

         ✅ **Note**:  
         他のRTOS tick周波数を使用する場合は、RTOS tick周波数に合わせてインターバル時間を調節してください。
         <a href="data/images/rl78g13_timer_driver_addition_detail_settings_ja.png" target="_blank"><img src="data/images/rl78g13_timer_driver_addition_detail_settings_ja.png"></a>

   1. システムタイマ用の割り込みハンドラを確認します。  
      `<プロジェクト名>/src/kernel/portable/Renesas/RL78/portasm.asm`内の`_vPortTickISR`のベクタテーブル番号が`0x38`であることを確認してください。（[動作環境](#動作環境)で使用するシステムタイマ（`12ビット・インターバル・タイマ`）の割り込みのベクタテーブル番号は`0x38`ですので、Blinkyデモからコピーしたportasm.asm の場合は変更不要です。）  

      ```C
      ;   /* 12bit interval timer */
          _vPortTickISR   .VECTOR 0x38
      ```

      ✅ **Note**:  
      他のMCUや周辺タイマを使用する場合は、周辺タイマの割り込みのベクタテーブル番号をハードウェアマニュアルで確認し、必要に応じて変更してください。

   1. コード生成で生成されるデフォルトの割り込みハンドラをビルド対象から外します。  

      1. `プロジェクト・エクスプローラー`内の`コード生成` - `周辺機能`をダブルクリックして表示される`コード生成`パースペクティブを開き、`コードを生成する`を実行します。この操作により、デフォルトの割り込みハンドラのコードが自動生成されます。

      1. `プロジェクト・エクスプローラー`内の`<プロジェクト名>/src/r_cg_it_user.c`ファイルを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`のチェックを付けてください。

         ✅ **Note**:  
         他のMCUや周辺タイマを使用する場合は、デフォルトの割り込みハンドラが実装されたファイルが異なります。  
         また、Smart Configuratorでは自動生成ファイルが`src/smc_gen/general/r_cg_<機能>_common_user.c`に配置されますが、Code Generator（周辺コード生成）では`src/r_cg_<機能>_user.c`に配置されます。ディレクトリとファイル名が異なる点に注意してください。

   1. コード生成で生成されたヘッダファイルをインクルードします。  
      `src/r_cg_userdefine.h`内の **`/* Start user code ...`と`/* End user code ...`コメントの間** に`r_cg_macrodriver.h`と`r_cg_it.h`をインクルードするコードを追加してください。

      ```C
      /* Start user code for function. Do not edit comment generated here */
      #include "r_cg_macrodriver.h"
      #include "r_cg_it.h"
      /* End user code. Do not edit comment generated here */
      ```

1. **FreeRTOS関連アプリケーションの実装**

   1. FreeRTOS設定を実施します。

      1. Blinkyデモに同梱されたFreeRTOS設定のディレクトリをプロジェクトにコピーしてください。
         * From [Blinkyデモ]: `r20an0819xx0100-rl78/RL78/rl78g14_fpb_blinky/src/application/config`
         * To [ユーザープロジェクト]: `<プロジェクト名>/src/application/config`

      1. FreeRTOS設定のインクルードパスを設定します。  
         `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
         * `"${workspace_loc:/${ProjName}/src/application/config}"`

      1. ユーザーのシステム要件に応じて、`src/application/config/FreeRTOSConfig.h` の設定マクロを調整してください。  
         設定マクロの詳細は[公式Webページ](https://www.freertos.org/Documentation/02-Kernel/03-Supported-devices/02-Customization)を参照してください。

         ✅ **Note**:  
         **使用するMCUやユーザーのシステム要件に依存するヒープサイズ設定（`configTOTAL_HEAP_SIZE`）** に注意してください。  

   1. フック関数とカーネル起動処理を実装します。

      1. Blinkyデモに同梱されたFreeRTOSスタートアップのディレクトリをプロジェクトにコピーしてください。
         * From [Blinkyデモ]: `r20an0819xx0100-rl78/RL78/rl78g14_fpb_blinky/src/application/startup`
         * To [ユーザープロジェクト]: `<プロジェクト名>/src/application/startup`

      1. FreeRTOSスタートアップのインクルードパスを設定します。  
         `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
         * `"${workspace_loc:/${ProjName}/src/application/startup}"`

      1. フック関数を確認します。  
         Blinkyデモ（RL78/G14向け）のスタートアップ実装は `src/application/startup/freertos_user.c`内の `vApplicationSetupTimerInterrupt()` 内で `R_IT_Start()` を呼び出す構成になっており、[動作環境](#動作環境)で使用するシステムタイマ（`12ビット・インターバル・タイマ`）と一致しているため、追加修正は不要です。

         ✅ **Note**:  
         他のMCUや周辺タイマを使用する場合やユーザーのシステム要件に応じて、フック関数を修正してください。

      1. カーネル起動処理を実装します。  
         `main()`を以下のように変更してください。  
         変更内容：`src/application/startup/freertos_user.c`内の`Processing_Before_Start_Kernel()`を呼び出した後に、スケジューラを起動する`vTaskStartScheduler()`を呼び出します。

         ✅ **Note**:  
         `main()`はBlinkyデモの`src/application/app/main.c`に実装されており、後述の「ユーザーアプリケーションの実装」手順でプロジェクトにコピーします。そのため、本手順の時点では`main()`はまだプロジェクト内に存在しません。

         ✅ **Note**:  
         `Processing_Before_Start_Kernel()` は、カーネルのスケジューラを開始する前にRTOSオブジェクトを生成する目的で用意されています。この関数の実装や呼び出しは任意であり、ユーザーのシステム要件に応じて変更できます。  
         また、Blinkyデモからコピーした`Processing_Before_Start_Kernel()`は、`main_task()`（`src/application/app/main.c`内に実装）をエントリ関数とするタスクを生成します。そのまま流用する場合は、`main_task()`もユーザーアプリケーションに追加実装してください。

1. **ユーザーアプリケーションの実装**

   1. Blinkyデモに同梱されたユーザーアプリケーションのディレクトリをプロジェクトにコピーしてください。
      * From [Blinkyデモ]: `r20an0819xx0100-rl78/RL78/rl78g14_fpb_blinky/src/application/app`
      * To [ユーザープロジェクト]: `<プロジェクト名>/src/application/app`

   1. ユーザーアプリケーションのインクルードパスを設定します。  
      `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
      * `"${workspace_loc:/${ProjName}/src/application/app}"`

   1. 周辺コード生成を介してLED接続ピン（LED1 (ポート P62)とLED2 (ポート P63)）を設定します。  
      接続ピンの詳細はボードのユーザーズマニュアルを参照してください。

      1. `プロジェクト・エクスプローラー`内の`コード生成` - `周辺機能` - `ポート`をダブルクリックします。

      1. `ポート6`タブの`P62`と`P63`を`出力`に設定します。

      1. 周辺コード生成の`コードを生成する`を実行します。

      1. Blinkyデモのソースコード（`src/application/app/user_task.c`）内のLEDポート操作箇所も実際のポート番号に合わせて修正します。

         ```C
         void vUserTask1(void *pvParameters)
         {
             ...
                 // /* LED0 */
                 // P4_bit.no3 ^= 1;
                 /* LED1 */
                 P6_bit.no2 ^= 1;
             ...
         }

         void vUserTask2(void *pvParameters)
         {
             ...
                 // /* LED1 */
                 // P4_bit.no4 ^= 1;
                 /* LED2 */
                 P6_bit.no3 ^= 1;
             ...
         }
         ```

   1. `src/r_main.c`をビルド対象から除外します。`src/application/app/main.c`に存在する`main()`との重複を解消するためです。  
      `プロジェクト・エクスプローラー`内の`<プロジェクト名>/src/r_main.c`ファイルを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`のチェックを付けてください。  

   1. ヒープサイズを調整します。

      1. `src/application/config/FreeRTOSConfig.h`内の`configTOTAL_HEAP_SIZE`を`2048`に変更してください。

      1. `src/application/app/user_task.c`内の`xTaskCreate()`の第3引数（`uxStackDepth`）の値を`128`に変更してください（"UserTask1"と"UserTask2"それぞれ）。

         ```C
         void user_task_start(void)
         {
             // xTaskCreate (vUserTask1, "UserTask1", 256, NULL, CFG_TSKPRI_USER_TASK1, &tskhdl_user_task1);
             // xTaskCreate (vUserTask2, "UserTask2", 256, NULL, CFG_TSKPRI_USER_TASK2, &tskhdl_user_task2);
             xTaskCreate (vUserTask1, "UserTask1", 128, NULL, CFG_TSKPRI_USER_TASK1, &tskhdl_user_task1);
             xTaskCreate (vUserTask2, "UserTask2", 128, NULL, CFG_TSKPRI_USER_TASK2, &tskhdl_user_task2);
         }
         ```

   1. `プロジェクト・エクスプローラー`内の`コード生成` - `周辺機能`をダブルクリックして表示される`コード生成`パースペクティブを開き、`コードを生成する`を実行します。  
      これにより、周辺コード生成上で設定した機能のソースコードが自動生成されます。

   ✅ **Note**:  
   独自のユーザーアプリケーションを実装する場合は、タスク・周辺ドライバ・割り込みハンドラを実装してください。周辺コード生成を介してRenesas製の周辺ドライバを追加できます。

1. **デバッグ設定**

   [開発環境](#開発環境)に示したデバッグ仕様に従って、以下のように設定してください。

   1. 周辺コード生成にて、オンチップ・デバッグ機能を使用するためのコードを生成します。

      1. `プロジェクト・エクスプローラー`内の`コード生成` - `周辺機能` - `クロック生成器`をダブルクリックし、`オンチップ・デバッグ設定`タブを開きます。

      1. `オンチップ・デバッグ動作設定`に`使用する`を、`エミュレータ設定`に`E2 Lite`を設定します。  
         <a href="data/images/rl78g13_debug_settings_onchip_debug_ja.png" target="_blank"><img src="data/images/rl78g13_debug_settings_onchip_debug_ja.png" height="240px"></a>

      1. 周辺コード生成の`コードを生成する`を実行します。

   1. ボードとデバッガ（E2 Lite）を接続します。RL78/G13 Target Boardの場合、E2 Liteとボードを規定のオンチップ・デバッグ用コネクタで接続し、ボードに電源を供給してください。

   1. `実行`メニュー - `デバッグの構成`を実行します。

   1. ポップアップ画面の左ペインからプロジェクトのデバッグ構成プロファイル（`<プロジェクト名> HardwareDebug`）を選択します。

   1. `Debugger`タブ - `Debug hardware`で、`E2 Lite (RL78)`を選択します。

   1. `Debugger`タブ - `Connection Settings`タブ - `エミュレータから電源供給 (最大 200mA)`で、`はい`を選択します。

   1. 必要に応じてその他のデバッグ設定を行ったのち、`適用`を実行して設定を確定してください。

1. **ビルド及びプログラム実行**

   1. `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロジェクトのビルド`を実行してください。

   1. ビルド成功後、`実行`メニュー - `デバッグ` - `Renesas GDB Hardware Debugging`を選択してデバッガを起動し、プログラムを実行してください。

   1. プログラムが正常に動作していることを確認します。  
      Blinkyデモのユーザーアプリケーションを流用した場合、LED1とLED2が点滅します。
