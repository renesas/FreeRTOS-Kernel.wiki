# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home.md) / [ホーム](ホーム.md) に戻る
* The English page is here: [How to create FreeRTOS project](How-to-create-FreeRTOS-project.md)

---

## はじめに

* このページでは、Renesas FreeRTOSのプロジェクト作成方法を概説します。
* Renesas FreeRTOSはe<sup>2</sup> studio上でFreeRTOSプロジェクトを作成して使用します。
  * e<sup>2</sup> studioはRenesas製MCU向けのEclipseベース統合開発環境 (IDE)です。
  * 最新のe<sup>2</sup> studioを入手するためには[RenesasのWebサイト](https://www.renesas.com/ja/software-tool/e-studio)にアクセスしてください。

## FreeRTOSプロジェクトの作成方法

FreeRTOSプロジェクトを作成するためには、通常下記のフローを実施します。

```mermaid
---
title: Flow of creating a FreeRTOS project
---
flowchart TD
    n1[Create an e2 studio project]
    n2[Add FreeRTOS]
    n3[Set up the FreeRTOS portable layer]
    n4[Set up the system timer]
    n5[Implement an application related to FreeRTOS]
    n6[Implement the user application]
    n1 --> n2
    subgraph Related to FreeRTOS
        n2 --> n3
        n3 --> n4
        n4 --> n5
    end
    n5 --> n6
```

各手順の概要:

* `Create an e2 studio project`: e<sup>2</sup> studioプロジェクトを新規作成します。
* `Add FreeRTOS`: FreeRTOSのソースファイルをe<sup>2</sup> studioプロジェクトに追加します。
* `Set up the FreeRTOS portable layer`: MCU依存の実装（FreeRTOS Portable層）をe<sup>2</sup> studioプロジェクトに設定します。
* `Set up the system timer`: FreeRTOSのシステムタイマとして使用する周辺タイマのドライバをe<sup>2</sup> studioプロジェクトに導入・設定します。  
  **作業を始める前に使用したい周辺タイマを検討しておく**（※）と、その後の作業をスムーズに行えます。
* `Implement an application related to FreeRTOS`: FreeRTOSに関連するアプリケーション層（FreeRTOS設定やFreeRTOS開始処理など）の実装を行います。
* `Implement the user application`: ユーザーアプリケーションを実装します。

✅ **Note**

* ※システムタイマの要件は、1 ms以上の周期（1000 Hz以下）で割り込み可能であることです。

### RX FreeRTOSプロジェクトの作成方法

RX MCUが**FreeRTOSプロジェクトのPG機能に対応しているか否か**によって、手順の詳細が異なります。各MCUのPG機能対応有無については[RX FreeRTOSについて](RX-FreeRTOSについて.md)を参照してください。  

FreeRTOSプロジェクトのPG機能に対応しているRX MCUは、`Create an e2 studio project`～`Implement an application related to FreeRTOS`手順をe<sup>2</sup> studioやSmart Configuratorが自動で実行します。よって、**ユーザーはほとんど`Implement the user application`手順を実施するだけでよく、手順を簡略化できます。**

PG機能に対応していないRX MCUは、`Create an e2 studio project`手順から順に手動で実施する必要があります。

手順の詳細は[How to create RX FreeRTOS project](How-to-create-RX-FreeRTOS.md)を参照してください。

### RL78 FreeRTOSプロジェクトの作成方法

RL78 MCUはFreeRTOSプロジェクトのPG機能に対応していません。そのため、`Create an e2 studio project`手順から順に手動で実施する必要があります。  
特に`Add FreeRTOS`手順について、**事前にダウンロードした[Blinkyデモ](https://www.renesas.com/ja/document/scd/rl78g14-rl78g23-freertos-blinky-demo-sample-code)** 内のFreeRTOSを使用してください。このFreeRTOSには、CC-RL向けFreeRTOS Portable層が含まれています。

手順の詳細は以下のページを参照してください。MCUが利用できるe<sup>2</sup> studioの"Coding Assistant settings"機能（**Code Generator対応/Smart Configurator対応**）によって手順が異なるため、ページを分けています。

* [Code Generator対応MCUのプロジェクト作成方法](RL78-FreeRTOSの作成方法-Code-Generator対応版.md)
* [Smart Configurator対応MCUのプロジェクト作成方法](RL78-FreeRTOSの作成方法-Smart-Configurator対応版.md)

合わせて、[RL78 FreeRTOSについて](RL78-FreeRTOSについて.md)を参照してください。このページには、RL78 FreeRTOSのサポートMCU一覧や各MCU向けのプロジェクト作成手順へのリンクが掲載されています。  

なお、上述のBlinkyデモには、[RL78/G14 Fast Prototyping Board](https://www.renesas.com/ja/design-resources/boards-kits/fpb-rl78g14)（Code Generator対応）および[RL78/G23-128p Fast Prototyping Board](https://www.renesas.com/ja/design-resources/boards-kits/fpb-rl78g23-128p)（Smart Configurator対応）向けのFreeRTOSプロジェクトが同梱されています。必要に応じてご参考ください。
