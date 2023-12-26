# Renesas/FreeRTOS-Kernel wiki

* Return to [[Home]] / [[ホーム]] に戻る
* The Englsih page is here: [[Technical description of kernel]]

**Now under construction.**

---

## コンフィグ

## スケジューリング

## 割り込み（xxxFromISR、割り込みレベル）

### 遅延割り込み

## ヒープメモリ

## クリティカルセクション

FreeRTOSでは下表の仕組みでクリティカルセクションを実現しています。
参考：[Mastering the FreeRTOS Real Time Kernel - a Hands On Tutorial Guide](https://www.freertos.org/Documentation/RTOS_book.html) 7.2章

| 関数<br>(クリティカルセクション突入/脱出) | クリティカルセクションの<br>実現方法 | 割り込み処理内<br>実行可否 | 説明 | 使用場面 |
| ---- | ---- | ---- | ---- | ---- |
| taskENTER_CRITICAL()/<br>taskEXIT_CRITICAL() | IPL制御 | 不可 | IPLをconfigMAX_SYSCALL_INTERRUPT_PRIORITYに<br>引き上げることでコンテキストスイッチを抑止（※1）し、<br>タスク内の保護対象コード領域が他のタスクから<br>アクセスされることを防ぐ。<br>ただし、configMAX_SYSCALL_INTERRUPT_PRIORITYよりも<br>大きい優先度である割り込みからのアクセスの場合は保護されない。 | 処理が非常に短いコード領域を<br>保護したい場合 |
| taskENTER_CRITICAL_FROM_ISR()/<br>taskEXIT_CRITICAL_FROM_ISR() | 同上 | 可能 | 同上 | 同上 |
| vTaskSuspendAll()/TaskResumeAll() | スケジューラの<br>一時停止／再開 | 不可<br>（※2） | スケジューラを一時停止（ロック）し、タスク内の<br>保護対象コード領域が他のタスクからアクセスされることを防ぐ。<br>ただし、割り込みは有効状態であるため、割り込み（※3）からの<br>アクセスの場合は保護されない。 | IPL制御では処理が長すぎるコード領域を<br>保護したい場合 |

* ※1：コンテキストスイッチはIPL == configKERNEL_INTERRUPT_PRIORITYのソフトウェア割り込みからトリガされるため。
* ※2：TaskResumeAll()の内部ではtaskENTER_CRITICAL() / taskEXIT_CRITICAL()が使用されているため。
* ※3：通常状態のタスクはIPL == 0 (最低レベル)である。
