# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home.md) / [ホーム](ホーム.md) に戻る
* The English page is here: [How to use RL78 FreeRTOS (with BSP SIS)](How-to-use-RL78-FreeRTOS-(with-BSP-SIS).md)

***

## BSP SIS対応デバイスのプロジェクト作成方法

この章では、BSP SISモジュールに対応したRL78デバイス向けのFreeRTOSプロジェクト作成手順を説明します。

### 手順の環境

以降の作成手順では、以下の動作環境のプロジェクトを例示します。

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
| システムタイマ | <ul><li>TML32 (32ビット・インターバル・タイマ)<ul><li>16ビット・カウンタ・モード</li><li>クロックソース: f<sub>IHP</sub> 48 MHz</li></ul></li><li>Tick周波数: 1 tick/ ms</li></ul> |
| [FreeRTOS メモリ割り当て実装](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/01-Memory-management) | heap_4 |

✅ **Note**:

* CC-RL向けPorting層を含むFreeRTOSはBlinkyデモに同梱されています。プロジェクト作成前にこれを**ダウンロードしてください**。
  * Blinkyデモは[RL78/G23-128p Fast Prototyping Board](https://www.renesas.com/ja/design-resources/boards-kits/fpb-rl78g23-128p)向けFreeRTOSプロジェクトを同梱しています。RL78/G23はRL78/G24と同じくBSP SISモジュールに対応しているため、ご参考ください。
* 上表で言及のない動作環境項目は、Blinkyデモの仕様に従います。
* ユーザーのシステム要件に合わせて動作環境をカスタマイズしてください。
* RL78/G24のデバイスや周辺機能の詳細は、[RL78/G24 ハードウェアマニュアル](https://www.renesas.com/ja/document/mah/rl78g24-users-manual-hardware-rev120)を参照してください。

### 作成手順

1. Bare-metalプロジェクト作成

   1. e2 studioを起動後、`ファイル`メニュー - `新規` - `Renesas C/C++ Project` - `Renesas RL78`を実行し、新規プロジェクト作成ウィザードを開いてください。

   1. `Renesas CC-RL C/C++ Executable Project` - `<プロジェクト名>`入力の後、使用する`Target Board`と`ターゲット・デバイス`を選択してください。  
      <a href="data/images/rl78g24_new_project_board_device_selection_ja.png" target="_blank"><img src="data/images/rl78g24_new_project_board_device_selection_ja.png" height="240px"></a>

   1. `Use Smart Configurator`にチェック - `Bare Metal - Minimal`にチェック - `終了`を実行してください。  
      <a href="data/images/rl78g24_new_project_SC_selection_ja.png" target="_blank"><img src="data/images/rl78g24_new_project_SC_selection_ja.png" height="240px"></a>  
      <a href="data/images/rl78g24_new_project_baremetal_minimal_selection_ja.png" target="_blank"><img src="data/images/rl78g24_new_project_baremetal_minimal_selection_ja.png" height="240px"></a>

   1. C言語規格をC99に変更します。  
      `プロジェクト・エクスプローラー`内のプロジェクトを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `言語` - `Cソース・ファイルの言語規格`を`C99言語規格`に変更してください。

1. FreeRTOS追加

   1. CC-RL向けFreeRTOSカーネルをユーザーのBare-metalプロジェクトに追加します。  
      Blinkyデモに同梱されたFreeRTOSカーネルのディレクトリをプロジェクトにコピーしてください。
      * From [Blinkyデモ]: r20an0819xx0100-rl78/RL78/rl78g23_fpb_blinky/src/kernel
      * To [ユーザープロジェクト]: src/kernel

   1. FreeRTOSのExamplesをビルド対象から外します。  
      `プロジェクト・エクスプローラー`内の"<プロジェクト名>/src/kernel/examples"フォルダを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`のチェックを付けてください。

   1. FreeRTOSの共通部のインクルードパスを設定します。  
      `プロジェクト・エクスプローラー`内のプロジェクトを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
       * `"${workspace_loc:/${ProjName}/src/kernel/include}"`

1. FreeRTOS Porting層の設定

   1. CC-RL向けPorting層とメモリ管理機能のみをビルド対象に設定します。

      1. 操作簡略化のために、最初にすべてのPorting層をビルド対象外にします。  
         `プロジェクト・エクスプローラー`内の"<プロジェクト名>/src/kernel/portable"フォルダを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`のチェックを付けてください。

      1. CC-RL向けPorting層を再びビルド対象にします。  
         `プロジェクト・エクスプローラー`内の"<プロジェクト名>/src/kernel/portable/Renesas/RL78"フォルダを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`の**チェックを外してください**。

      1. メモリ管理機能（heap_4.c）を再びビルド対象にします。  
         `プロジェクト・エクスプローラー`内の"<プロジェクト名>/src/kernel/portable/MemMang"フォルダを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`の**チェックを外してください**。  
         次に、"<プロジェクト名>/src/kernel/portable/MemMang"フォルダ配下の以下ファイルを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`の**チェックを付けてください**。  
         ✅ **Note**:  
         複数ファイルに対してビルド除外操作を実行できないので、各ファイルごとにビルド除外してください。
         * heap_1.c
         * heap_2.c
         * heap_3.c
         * heap_5.c

      1. 正しく設定できている場合、`プロジェクト・エクスプローラー`内のporting層は下図のようになります。  
         <a href="data/images/rl78_porting_layer_settings_ja.png" target="_blank"><img src="data/images/rl78_porting_layer_settings_ja.png" height="240px"></a>

   1. CC-RL向けPorting層のインクルードパスを設定します。  
      `プロジェクト・エクスプローラー`内のプロジェクトを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
       * `"${workspace_loc:/${ProjName}/src/kernel/portable/Renesas/RL78}"`

   1. ソフトウェア割り込み（`BRK`命令実行によって発生するベクタ割り込み）の割り込みハンドラを設定します。  
      "<プロジェクト名>/src/kernel/portable/Renesas/RL78/portasm.asm"内の下記コードは、`_vPortYield`をソフトウェア割り込みの割り込みハンドラとして指定することを意図しています。  
      デバイスのソフトウェア割り込みのベクタテーブル番号をハードウェアマニュアルで確認し、必要に応じて正しいベクタテーブル番号に変更してください。  

      ```C
      ;   /* brk */
          _vPortYield     .VECTOR 0x7E
      ```

      ✅ **Note**:  
      RL78/G23とRL78/G24のソフトウェア割り込みのベクタテーブル番号は両方とも`0x7E`ですので、Blinkyデモからコピーしたportasm.asm の場合は変更不要です。

1. システムタイマ設定

   本手順で例示するシステムタイマの仕様は[動作環境](#動作環境)を参照してください。

   1. SCを利用して、システムタイマ設定に関連するハードウェアを事前設定します。

      ✅ **Note**:  
      本来、**ハードウェア設定はシステムタイマ設定から独立して行われるべき手順**ですが、便宜上、システムタイマ設定の一部として説明します。

      1. SCを開きます（`プロジェクト・エクスプローラー`内の"<プロジェクト名>.scfg"をダブルクリックします）。

      1. システムタイマに使用する周辺タイマのクロックソースを設定します。  
         SCの`クロック`タブを開き、メイン・システム・クロックや周辺タイマに供給するクロックの周波数や関連事項を設定します。  
         <a href="data/images/rl78g24_clock_settings_main_clock_ja.png" target="_blank"><img src="data/images/rl78g24_clock_settings_main_clock_ja.png" height="240px"></a>
         <a href="data/images/rl78g24_clock_settings_clock_source_ja.png" target="_blank"><img src="data/images/rl78g24_clock_settings_clock_source_ja.png" height="240px"></a>

   1. SCを利用して、システムタイマに使用する周辺タイマのドライバを導入します。  

      1. SCの`コンポーネント`タブ - `コンポーネントを追加`を実行し、ソフトウェアコンポーネントの選択画面を開きます。  
         <a href="data/images/rl78g24_timer_driver_addition_component_view_ja.png" target="_blank"><img src="data/images/rl78g24_timer_driver_addition_component_view_ja.png" height="240px"></a>

      1. 導入する周辺タイマのドライバ（本手順で例示する[動作環境](#動作環境)の場合、`インターバル・タイマ`）を選択し`次へ`を実行したのち、  
         具体的な周辺タイマを選択し、`終了`を実行します。  
         <a href="data/images/rl78g24_timer_driver_addition_component_selection_1_ja.png" target="_blank"><img src="data/images/rl78g24_timer_driver_addition_component_selection_1_ja.png" height="240px"></a>
         <a href="data/images/rl78g24_timer_driver_addition_component_selection_2_ja.png" target="_blank"><img src="data/images/rl78g24_timer_driver_addition_component_selection_2_ja.png" height="240px"></a>

      1. 先ほど導入した周辺タイマ（`コンポーネント`タブ内の左ペインに表示）を選択し、周辺タイマの詳細を設定します。  
         使用するTick周波数に合わせて、周辺タイマの割り込み頻度（下図では`インターバル時間`設定）を調節してください。Tick周波数を1 tick/ msに指定する場合、割り込み頻度は1 回/ ms (1000 Hz)です。  
         <a href="data/images/rl78g24_timer_driver_addition_detail_settings_ja.png" target="_blank"><img src="data/images/rl78g24_timer_driver_addition_detail_settings_ja.png" height="240px"></a>

   1. システムタイマ用の割り込みハンドラを設定します。  
      "<プロジェクト名>/src/kernel/portable/Renesas/RL78/portasm.asm"内の下記コードは、システムタイマに使用する周辺タイマ割り込みの割り込みハンドラとして`_vPortTickISR`を指定することを意図しています。  
      周辺タイマの割り込みのベクタテーブル番号をハードウェアマニュアルで確認し、必要に応じて正しいベクタテーブル番号に変更してください。  

      ```C
      ;   /* 32bit interval timer */
          _vPortTickISR   .VECTOR 0x38
      ```

      ✅ **Note**:  
      この手順で例示する周辺タイマ（[動作環境](#動作環境)を参照）の割り込みのベクタテーブル番号は`0x38`ですので、Blinkyデモからコピーしたportasm.asm の場合は変更不要です。

   1. コード生成モジュールに含まれるデフォルトの割り込みハンドラをビルド対象から外します。  

      1. SCを開き（`プロジェクト・エクスプローラー`内の"<プロジェクト名>.scfg"をダブルクリックします）、`コードの生成`を実行します。この操作により、コード生成モジュールに含まれるデフォルトの割り込みハンドラのコードが自動生成されます。

      1. `プロジェクト・エクスプローラー`内の"<プロジェクト名>/src/smc_gen/general/r_cg_<モジュール名>_common_user.c"ファイルを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ビルドからリソースを除外`のチェックを付けてください。

1. FreeRTOS関連アプリケーションの実装

   1. FreeRTOS設定を実施します。

      1. Blinkyデモに同梱されたFreeRTOS設定のディレクトリをプロジェクトにコピーしてください。
         * From [Blinkyデモ]: r20an0819xx0100-rl78/RL78/rl78g23_fpb_blinky/src/application/config
         * To [ユーザープロジェクト]: src/application/config

      1. FreeRTOS設定のインクルードパスを設定します。  
         `プロジェクト・エクスプローラー`内のプロジェクトを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
         * `"${workspace_loc:/${ProjName}/src/application/config}"`

      1. ユーザーのシステム要件に応じて、"src/application/config/FreeRTOSConfig.h" の設定マクロを調整してください。  
         設定マクロの詳細は[公式Webページ](https://www.freertos.org/Documentation/02-Kernel/03-Supported-devices/02-Customization)を参照してください。

         ✅ **Note**:  
         **使用するデバイスやユーザーのシステム要件に依存するヒープサイズ設定（`configTOTAL_HEAP_SIZE`）** に注意してください。  

   1. フック関数とカーネル起動処理を実装します。

      1. Blinkyデモに同梱されたFreeRTOSスタートアップのディレクトリをプロジェクトにコピーしてください。
         * From [Blinkyデモ]: r20an0819xx0100-rl78/RL78/rl78g23_fpb_blinky/src/application/startup
         * To [ユーザープロジェクト]: src/application/startup

      1. FreeRTOSスタートアップのインクルードパスを設定します。  
         `プロジェクト・エクスプローラー`内のプロジェクトを右クリックし、`プロパティ` - `C/C++ ビルド` - `設定` - `ツール設定`タブ - `Compiler` - `ソース` - `インクルード・ファイルを検索するフォルダ`に以下のファイルパスを追加してください。
         * `"${workspace_loc:/${ProjName}/src/application/startup}"`

      1. フック関数を必要に応じて変更してください。  
         "src/application/startup"配下のフック関数（`vApplicationIdleHook()`など）はBlinkyデモの動作環境を前提として実装されています。ユーザーのシステム要件や使用する周辺タイマに合わせて修正してください。

         ✅ **Note**:  
         **システムタイマ用の周辺タイマに依存する `vApplicationSetupTimerInterrupt()` と `vApplicationTickHook()`** に注意してください。  
         本手順で例示する[動作環境](#動作環境)の場合、Blinkyデモ（RL78/G23向け）から以下の変更が必要です。
         * `vApplicationSetupTimerInterrupt()` 内の `R_Config_ITL_Start()` 呼び出しを、[動作環境](#動作環境)向けの `R_Config_ITL000_ITL001_Start()` 呼び出しに変更
         * `vApplicationTickHook()` 内に `ITLS0 = 0U;` を追加し、タイマ割り込みごとに割り込み要求信号（INTITL）をLowに設定（詳細はハードウェアマニュアルを参照）

      1. カーネル起動処理を実装します。  
         "src/application/startup/freertos_user.c"内の `Processing_Before_Start_Kernel()` を呼び出した後に `vTaskStartScheduler()` を呼び出すように、`main()` を変更してください。  
         `Processing_Before_Start_Kernel()`は、カーネルのスケジューラを開始する前にRTOSオブジェクトを生成する目的で用意しており、この関数の実装や呼び出しは任意です。

         ✅ **Note**:  
         Blinkyデモからコピーした`Processing_Before_Start_Kernel()`は、`main_task()`をエントリ関数とするタスクを生成します。そのまま流用する場合は、`main_task()`もユーザーアプリケーションに追加実装してください。  

   1. BSP SISモジュールをFreeRTOSと連携します。  

      1. SCを開き（`プロジェクト・エクスプローラー`内の"<プロジェクト名>.scfg"をダブルクリックします）、`コードの生成`を実行します。

      1. "src/smc_gen/r_config/r_bsp_config.h"内の`BSP_CFG_RTOS_USED`の設定値を`1`に変更してください。

      1. "src/smc_gen/r_config/r_bsp_config.inc"内の`BSP_CFG_ASM_RTOS_USED`の設定値を`1`に変更してください。

1. ユーザーアプリケーションの実装

   1. ユーザーのシステム要件に応じて、タスクや周辺ドライバ、割り込みハンドラを実装します。  
      SCを介してRenesas製の周辺ドライバを追加できるため、必要に応じてご利用ください。

   1. SCを開き（`プロジェクト・エクスプローラー`内の"<プロジェクト名>.scfg"をダブルクリックします）、`コードの生成`を実行します。  
      これにより、SC上で設定したコード生成モジュール（CGモジュール及びSISモジュール）のソースコードが自動生成されます。

      ✅ **Note**:  
      本手順で例示する[動作環境](#動作環境)にBlinkyデモ（RL78/G23向け）のユーザーアプリケーションを流用する場合、以下の変更が必要です。  
      * Blinkyデモに同梱されたユーザーアプリケーションのディレクトリをプロジェクトにコピー
        * From [Blinkyデモ]: r20an0819xx0100-rl78/RL78/rl78g23_fpb_blinky/src/application/app
        * To [ユーザープロジェクト]: src/application/app
      * ユーザーアプリケーションのインクルードパスを設定
        * `"${workspace_loc:/${ProjName}/src/application/app}"`
      * SCを介してLED接続ピン（LED1 (ポート P62)とLED2 (ポート P63)）を設定
        * 接続ピンの詳細はボードのユーザーズマニュアルを参照
        * I/Oポートのドライバ（`ポート`）を導入
        * SCの`コンポーネント`タブ - `ポート`ドライバの詳細設定にて、`PORT6`にチェックを付ける
        * `PORT6`タブで`P62`と`P63`それぞれを`出力`に設定
        * SCの`コードの生成`を実行
      * "src/<プロジェクト名>.c"を削除（"src/application/app/main.c"に存在する`main()`の重複を解消するため）

1. デバッグ設定

   本手順で例示するデバッグの仕様は[開発環境](#開発環境)を参照してください。

   1. ボードとデバッガを接続します（COMポートデバッグの場合は、ボードをe2 studioを起動しているWindows PCにUSBシリアル接続してください）。

   1. `実行`メニュー - `デバッグの構成`を実行します。

   1. ポップアップ画面の左ペインからプロジェクトのデバッグ構成プロファイル（`<プロジェクト名> HardwareDebug`）を選択します。

   1. `Debugger`タブ - `Connection Settings`タブ - `COMポート`に、ボードとの接続に使用しているCOMポート番号を設定してください。

   1. 必要に応じてその他のデバッグ設定を行ったのち、`適用`を実行して設定を確定してください。

1. ビルド及びプログラム実行

   1. `プロジェクト・エクスプローラー`内のプロジェクトを右クリックし、`プロジェクトのビルド`を実行してください。

   1. ビルド成功後、`実行`メニュー - `デバッグ`を選択してデバッガを起動し、プログラムを実行してください。
