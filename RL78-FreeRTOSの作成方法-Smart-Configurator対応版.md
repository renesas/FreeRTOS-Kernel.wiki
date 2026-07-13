# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home) / [ホーム](ホーム) に戻る
* The English page is here: [How to create RL78 FreeRTOS project (with Smart Configurator)](How-to-create-RL78-FreeRTOS-with-Smart-Configurator)

***

## Smart Configurator対応MCUのプロジェクト作成方法

この章では、Smart Configuratorに対応したRL78 MCU向けのFreeRTOSプロジェクト作成手順を説明します。

### 手順の環境

以降の作成手順では、以下の環境のプロジェクトを例示します。

#### 開発環境

| 項目 | ツール名 (バージョン) |
| ---- | ---- |
| ボード | [RL78/G24 Fast Prototyping Board](https://www.renesas.com/ja/design-resources/boards-kits/fpb-rl78g24) |
| IDE | e<sup>2</sup> studio (2026-04.2) |
| コンパイラ | CC-RL (V1.16.00) |
| ハードウェア デバッグ設定 | COMポート |

#### 動作環境

| 項目 | 仕様 |
| ---- | ---- |
| メイン・システム・クロック | <ul><li>高速オンチップ・オシレータ</li><li>周波数: 48 MHz</li></ul> |
| FreeRTOS | V11.1.0<br>([Blinkyデモ](https://www.renesas.com/ja/document/scd/rl78g14-rl78g23-freertos-blinky-demo-sample-code) (R20AN0819JJ0100) から入手) |
| システムタイマ | <ul><li>32 ビット・インターバル・タイマ（TML32）<ul><li>16 ビット・カウンタ・モード</li><li>クロックソース: f<sub>IHP</sub> 48 MHz</li></ul></li><li>RTOS tick周波数: 1 tick/ ms</li></ul> |
| [FreeRTOS メモリ割り当て実装](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/01-Memory-management) | heap_4 |
| ユーザーアプリケーション | <ul><li>Blinkyデモを流用<ul><li>1 秒間隔でLED1 を点滅</li><li>2 秒間隔でLED2 を点滅</li></ul></li></ul> |

✅ **Note**:

* CC-RL向けPortable層を含むFreeRTOSはBlinkyデモに同梱されています。プロジェクト作成前にこれを**ダウンロードしてください**。
* 上表で言及のない動作環境項目は、Blinkyデモの仕様に従います。
* ユーザーのシステム要件に合わせて動作環境をカスタマイズしてください。
* RL78/G24のMCUや周辺機能の詳細は、[RL78/G24 ハードウェアマニュアル](https://www.renesas.com/ja/document/mah/rl78g24-users-manual-hardware-rev120)を参照してください。

### 作成手順

1. **Bare-metalプロジェクト作成**

   1. e<sup>2</sup> studioを起動後、`ファイル`メニュー - `新規` - `Renesas C/C++ Project` - `Renesas RL78`を実行し、新規プロジェクト作成ウィザードを開いてください。

   1. `Renesas CC-RL C/C++ Executable Project` - `<プロジェクト名>`入力の後、`Target Board`に`RL78G24_FastPrototypingBoard`を選択（、および使用する`ターゲット・デバイス`を選択）します。  
      その後、`次へ`を実行してください。  
      <a href="data/images/rl78g24_new_project_board_device_selection_ja.png" target="_blank"><img src="data/images/rl78g24_new_project_board_device_selection_ja.png" height="240px"></a>

   1. `Use Smart Configurator`にチェック - `Bare Metal - Minimal`にチェック - `終了`を実行してください。  
      <a href="data/images/rl78g24_new_project_SC_selection_ja.png" target="_blank"><img src="data/images/rl78g24_new_project_SC_selection_ja.png" height="240px"></a>  
      <a href="data/images/rl78g24_new_project_baremetal_minimal_selection_ja.png" target="_blank"><img src="data/images/rl78g24_new_project_baremetal_minimal_selection_ja.png" height="240px"></a>

   1. C言語規格をC99に変更します。  
      `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `言語` - `Cソース・ファイルの言語規格`を`C99言語規格`に変更してください。

1. **FreeRTOS追加**

   1. CC-RL向けFreeRTOSカーネルをユーザーのBare-metalプロジェクトに追加します。  
      Blinkyデモに同梱されたFreeRTOSカーネルのディレクトリをプロジェクトにコピーしてください。
      * From [Blinkyデモ]: `r20an0819xx0100-rl78/RL78/rl78g23_fpb_blinky/src/kernel`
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
      `<プロジェクト名>/src/kernel/portable/Renesas/RL78/portasm.asm`内の`_vPortYield`のベクタテーブル番号が`0x7E`であることを確認してください。（RL78/G23とRL78/G24のソフトウェア割り込みのベクタテーブル番号は両方とも`0x7E`ですので、Blinkyデモからコピーしたportasm.asm の場合は変更不要です。）  

      ```C
      ;   /* brk */
          _vPortYield     .VECTOR 0x7E
      ```

      ✅ **Note**:  
      他のMCUを使用する場合は、ソフトウェア割り込みのベクタテーブル番号をハードウェアマニュアルで確認し、必要に応じて変更してください。  

1. **システムタイマ設定**

   本手順で例示するシステムタイマの仕様は[動作環境](#動作環境)を参照してください。

   1. Smart Configuratorを利用して、システムタイマ設定に関連するハードウェアを事前設定します。

      ✅ **Note**:  
      本来、**ハードウェア設定はシステムタイマ設定から独立して行われるべき手順**ですが、便宜上、システムタイマ設定の一部として説明します。

      1. Smart Configuratorを開きます（`プロジェクト・エクスプローラー`内の`<プロジェクト名>.scfg`をダブルクリックします）。

      1. システムタイマに使用する周辺タイマのクロックソースを設定します。  
         Smart Configuratorの`クロック`タブを開き、メイン・システム・クロックや周辺タイマに供給するクロックの周波数や関連事項を設定します。具体的には、`高速オンチップ・オシレータ`の`周波数`を`48`MHzに、`fIHP`を`48`MHzに設定してください。  
         <a href="data/images/rl78g24_clock_settings_main_clock_ja.png" target="_blank"><img src="data/images/rl78g24_clock_settings_main_clock_ja.png" height="240px"></a>
         <a href="data/images/rl78g24_clock_settings_clock_source_ja.png" target="_blank"><img src="data/images/rl78g24_clock_settings_clock_source_ja.png" height="240px"></a>

   1. Smart Configuratorを利用して、システムタイマに使用する周辺タイマのドライバを導入します。  

      1. Smart Configuratorの`コンポーネント`タブ - `コンポーネントを追加`を実行し、ソフトウェアコンポーネントの選択画面を開きます。  
         <a href="data/images/rl78g24_timer_driver_addition_component_view_ja.png" target="_blank"><img src="data/images/rl78g24_timer_driver_addition_component_view_ja.png" height="240px"></a>

      1. コンポーネントの種類として`インターバル・タイマ`を選択し、`次へ`を実行します。  
         <a href="data/images/rl78g24_timer_driver_addition_component_selection_1_ja.png" target="_blank"><img src="data/images/rl78g24_timer_driver_addition_component_selection_1_ja.png" height="240px"></a>

      1. `動作`に`16 ビット・カウンタ・モード`を、`リソース`に`ITL000_ITL001`を選択し、`終了`を実行します。  
         <a href="data/images/rl78g24_timer_driver_addition_component_selection_2_ja.png" target="_blank"><img src="data/images/rl78g24_timer_driver_addition_component_selection_2_ja.png" height="240px"></a>

      1. 先ほど導入した`ITL000_ITL001`（`コンポーネント`タブ内の左ペインに表示）を選択し、`動作クロック (fITL0)`を`fIHP`に、`クロック・ソース`を`fITL0`に設定した後、`インターバル時間`を`1` `ms`に設定してください。  

         ✅ **Note**:  
         他のRTOS tick周波数を使用する場合は、RTOS tick周波数に合わせてインターバル時間を調節してください。
         <a href="data/images/rl78g24_timer_driver_addition_detail_settings_ja.png" target="_blank"><img src="data/images/rl78g24_timer_driver_addition_detail_settings_ja.png" height="240px"></a>

   1. システムタイマ用の割り込みハンドラを確認します。  
      `<プロジェクト名>/src/kernel/portable/Renesas/RL78/portasm.asm`内の`_vPortTickISR`のベクタテーブル番号が`0x38`であることを確認してください。（[動作環境](#動作環境)で使用するシステムタイマ（`ITL000_ITL001`）の割り込みのベクタテーブル番号は`0x38`ですので、Blinkyデモからコピーしたportasm.asm の場合は変更不要です。）  

      ```C
      ;   /* 32bit interval timer */
          _vPortTickISR   .VECTOR 0x38
      ```

      ✅ **Note**:  
      他のMCUや周辺タイマを使用する場合は、周辺タイマの割り込みのベクタテーブル番号をハードウェアマニュアルで確認し、必要に応じて変更してください。

   1. Smart Configuratorで生成されるデフォルトの割り込みハンドラをビルド対象から外します。  

      1. Smart Configuratorを開き（`プロジェクト・エクスプローラー`内の`<プロジェクト名>.scfg`をダブルクリックします）、`コードの生成`を実行します。この操作により、デフォルトの割り込みハンドラのコードが自動生成されます。

      1. `プロジェクト・エクスプローラー`内の`<プロジェクト名>/src/smc_gen/general/r_cg_itl_common_user.c`ファイルを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`のチェックを付けてください。

         ✅ **Note**:  
         他のMCUや周辺タイマを使用する場合は、デフォルトの割り込みハンドラが実装されたファイルが異なります。

1. **FreeRTOS関連アプリケーションの実装**

   1. FreeRTOS設定を実施します。

      1. Blinkyデモに同梱されたFreeRTOS設定のディレクトリをプロジェクトにコピーしてください。
         * From [Blinkyデモ]: `r20an0819xx0100-rl78/RL78/rl78g23_fpb_blinky/src/application/config`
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
         * From [Blinkyデモ]: `r20an0819xx0100-rl78/RL78/rl78g23_fpb_blinky/src/application/startup`
         * To [ユーザープロジェクト]: `<プロジェクト名>/src/application/startup`

      1. FreeRTOSスタートアップのインクルードパスを設定します。  
         `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
         * `"${workspace_loc:/${ProjName}/src/application/startup}"`

      1. Blinkyデモ（RL78/G23向け）からコピーしたフック関数ファイルを、[動作環境](#動作環境)に合わせて変更します。  
         具体的には以下の2点を変更してください。
         * `vApplicationSetupTimerInterrupt()`（`freertos_user.c`内）: `R_Config_ITL_Start()` の代わりに、 `R_Config_ITL000_ITL001_Start()` の呼び出しに変更してください。
         * `vApplicationTickHook()`（`freertos_start.c`内）: 関数本体に `ITLS0 = 0U;` が実装されていることを確認してください。タイマ割り込みごとに割り込み要求信号（INTITL）をLowに設定するためです（詳細はハードウェアマニュアルを参照）。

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

   1. コード生成したコードをFreeRTOSと連携します。  

      1. Smart Configuratorを開き（`プロジェクト・エクスプローラー`内の`<プロジェクト名>.scfg`をダブルクリックします）、`コードの生成`を実行します。

      1. `src/smc_gen/r_config/r_bsp_config.h`内の`BSP_CFG_RTOS_USED`の設定値を`1`に変更してください。

      1. `src/smc_gen/r_config/r_bsp_config.inc`内の`BSP_CFG_ASM_RTOS_USED`の設定値を`1`に変更してください。

1. **ユーザーアプリケーションの実装**

   1. Blinkyデモに同梱されたユーザーアプリケーションのディレクトリをプロジェクトにコピーしてください。
      * From [Blinkyデモ]: `r20an0819xx0100-rl78/RL78/rl78g23_fpb_blinky/src/application/app`
      * To [ユーザープロジェクト]: `<プロジェクト名>/src/application/app`

   1. ユーザーアプリケーションのインクルードパスを設定します。  
      `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
      * `"${workspace_loc:/${ProjName}/src/application/app}"`

   1. Smart Configuratorを介してLED接続ピン（LED1 (ポート P62)とLED2 (ポート P63)）を設定します。  
      接続ピンの詳細はボードのユーザーズマニュアルを参照してください。

      1. I/Oポートのドライバを導入します。  
         Smart Configuratorの`コンポーネント`タブ - `コンポーネントを追加`を実行し、ソフトウェアコンポーネントの選択画面を開きます。  
         コンポーネントの種類として`ポート`を選択し、`次へ`を実行します。その後、`リソース`に`Port`を選択し、`終了`を実行します。

      1. Smart Configuratorの`コンポーネント`タブ - `ポート`ドライバの詳細設定にて、`PORT6`にチェックを付けます。

      1. `PORT6`タブで`P62`と`P63`それぞれを`出力`に設定します。

      1. Smart Configuratorの`コードの生成`を実行します。

   1. `src/<プロジェクト名>.c`をビルド対象から除外します。`src/application/app/main.c`に存在する`main()`との重複を解消するためです。  
      `プロジェクト・エクスプローラー`内の`<プロジェクト名>/src/<プロジェクト名>.c`ファイルを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`のチェックを付けてください。  

   1. Smart Configuratorを開き（`プロジェクト・エクスプローラー`内の`<プロジェクト名>.scfg`をダブルクリックします）、`コードの生成`を実行します。  
      これにより、Smart Configurator上で設定したコード生成（及びSISモジュール）のソースコードが自動生成されます。

   ✅ **Note**:  
   独自のユーザーアプリケーションを実装する場合は、タスク・周辺ドライバ・割り込みハンドラを実装してください。Smart Configuratorを介してRenesas製の周辺ドライバを追加できます。

1. **デバッグ設定**

   本手順で例示するデバッグの仕様は[開発環境](#開発環境)を参照してください。

   1. ボードとデバッガを接続します（COMポートデバッグの場合は、ボードをe<sup>2</sup> studioを起動しているWindows PCにUSBシリアル接続してください）。

   1. `実行`メニュー - `デバッグの構成`を実行します。

   1. ポップアップ画面の左ペインからプロジェクトのデバッグ構成プロファイル（`<プロジェクト名> HardwareDebug`）を選択します。

   1. `Debugger`タブ - `Connection Settings`タブ - `COMポート`に、ボードとの接続に使用しているCOMポート番号を設定してください。

   1. 必要に応じてその他のデバッグ設定を行ったのち、`適用`を実行して設定を確定してください。

1. **ビルド及びプログラム実行**

   1. `プロジェクト・エクスプローラー`内の`<プロジェクト名>`を右クリックし、`プロジェクトのビルド`を実行してください。

   1. ビルド成功後、`実行`メニュー - `デバッグ` - `Renesas GDB Hardware Debugging`を選択してデバッガを起動し、プログラムを実行してください。

   1. プログラムが正常に動作していることを確認します。  
      Blinkyデモのユーザーアプリケーションを流用した場合、LED1とLED2が点滅します。
