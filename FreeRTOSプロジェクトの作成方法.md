# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home.md) / [ホーム](ホーム.md) に戻る
* The English page is here: [How to create FreeRTOS project](How-to-create-FreeRTOS-project.md)

---

## Introduction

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
    n1[Create e2 studio project]
    n2[Add FreeRTOS]
    n3[Set up FreeRTOS porting layer]
    n4[Set up system timer]
    n5[Implement application related to FreeRTOS]
    n6[Implement user application]
    n1 --> n2
    subgraph Related to FreeRTOS
        n2 --> n3
        n3 --> n4
        n4 --> n5
    end
    n5 --> n6
```

各手順の概要:

* `Create e2 studio project`: e<sup>2</sup> studioプロジェクトを新規作成します。
* `Add FreeRTOS`: FreeRTOSのソースファイルをプロジェクトに追加します。
* `Set up FreeRTOS porting layer`: MCU依存の実装（FreeRTOSポーティング層）をe<sup>2</sup> studioプロジェクトに設定します。
* `Set up system timer`: FreeRTOSのシステムタイマとして使用する周辺タイマのドライバをe<sup>2</sup> studioプロジェクトに導入・設定します。  
  **作業を始める前に使用したい周辺タイマを検討しておく**（※）と、その後の作業をスムーズに行えます。
* `Implement application related to FreeRTOS`: FreeRTOSに関連するアプリケーション層（FreeRTOS設定やFreeRTOS開始処理など）の実装を行います。
* `Implement user application`: ユーザーアプリケーションを実装します。

✅ **Note**

* ※システムタイマの要件は、1 ms以上の周期（1000 Hz以下）で割り込み可能であることです。

### RX FreeRTOSプロジェクトの作成方法

RX MCUが**FreeRTOSプロジェクトのPG機能に対応しているか否か**によって、手順の詳細が異なります。各MCUのPG機能対応有無については[RX FreeRTOSについて](RX-FreeRTOSについて.md)を参照してください。  

FreeRTOSプロジェクトのPG機能に対応しているRX MCUは、`Create e2 studio project`～`Implement application related to FreeRTOS`手順をe<sup>2</sup> studioやSmart Configuratorが自動で実行します。よって、**ユーザーはほとんど`Implement user application`手順を実施するだけでよく、手順を簡略化できます。**

PG機能に対応していないRX MCUは、`Create e2 studio project`手順から順に手動で実施する必要があります。

手順の詳細は[How to create RX FreeRTOS project](How-to-create-RX-FreeRTOS.md)を参照してください。

### RL78 FreeRTOSプロジェクトの作成方法

RL78 MCUはFreeRTOSプロジェクトのPG機能に対応していません。そのため、`Create e2 studio project`手順から順に手動で実施する必要があります。RL78 FreeRTOSのサポートMCUや制限事項については[RL78 FreeRTOSについて](RL78-FreeRTOSについて.md)を参照してください。

[RL78/G14 Fast Prototyping Board](https://www.renesas.com/ja/design-resources/boards-kits/fpb-rl78g14)（BSP SISモジュール非対応）および[RL78/G23-128p Fast Prototyping Board](https://www.renesas.com/ja/design-resources/boards-kits/fpb-rl78g23-128p)（BSP SISモジュール対応）を使用する場合は、専用の⚠️[Blinkyデモ](https://www.renesas.com/ja/document/scd/rl78g14-rl78g23-freertos-blinky-demo-sample-code)を利用できます。**BlinkyデモのZIPファイルをダウンロードし、同梱されたドキュメントに従ってBlinkyデモのe<sup>2</sup> studioプロジェクトを導入してください。**

上記以外のMCU・ボードを使用する場合は、`Add FreeRTOS`手順でBlinkyデモのFreeRTOSファイルを流用します。そのため、**Blinkyデモを事前にダウンロードすることをおすすめします。**  
手順の詳細は以下のページを参照してください。MCUが**BSP SISモジュールに対応しているか否か**によって、e<sup>2</sup> studioのGUI（より正確には、利用できる"Coding Assistant settings"機能）が異なるため、手順を分けています。各MCUのBSP SISモジュール対応有無については[RL78 FreeRTOSについて](RL78-FreeRTOSについて.md)を確認し、該当する作成方法を参照してください。

* [BSP SISモジュール対応MCUのプロジェクト作成方法](RL78-FreeRTOSの作成方法-BSP-SIS対応版.md)
* [BSP SISモジュール非対応MCUのプロジェクト作成方法](RL78-FreeRTOSの作成方法-BSP-SIS非対応版.md)
