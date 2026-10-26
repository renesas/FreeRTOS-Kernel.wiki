# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home) / [ホーム](ホーム) に戻る
* The Japanese page is here: [RL78 FreeRTOSについて](RL78-FreeRTOSについて)

---

## Supported MCUs (RL78 FreeRTOS)

A list of the microcontrollers supported by FreeRTOS for the RL78 and folders of the portable layer that must be selected are summarized in the table below. Links to the methods for creating projects for each MCU (Code Generator support or Smart Configurator support) are also given in the table.  
The “MCU Group” column lists microcontrollers for which operation has been confirmed. Users cannot receive technical support through “support tickets” for [Renesas Technical Support](Home#renesas-support) in the case of microcontrollers for which operation has not yet been confirmed.

<table>
  <colgroup><col><col><col><col><col></colgroup>
  <tbody>
    <tr>
      <th style="text-align: center;" colspan="2">RL78 MCU</th>
      <th style="text-align: center;">Portable Layer</th>
      <th style="text-align: center;" rowspan="2">Methods for Creating Projects</th>
    </tr>
    <tr>
      <th style="text-align: center;">MCU Group</th>
      <th style="text-align: center;">CPU Core Type</th>
      <th style="text-align: center;">CC-RL Compiler</th>
    </tr>
    <tr>
      <td style="text-align: left;">
        RL78/G13
      </td>
      <td style="text-align: center;">RL78-S2</td>
      <td style="text-align: center;" rowspan="3">Renesas/RL78</td>
      <td style="text-align: center;" rowspan="2"><a href="How-to-create-RL78-FreeRTOS-with-Code-Generator">Method using the Code Generator</a></td>
    </tr>
    <tr>
      <td style="text-align: left;">
        RL78/G14
      </td>
      <td style="text-align: center;" rowspan="2">RL78-S3</td>
    </tr>
    <tr>
      <td style="text-align: left;">
        RL78/G21<br>RL78/G23<br>RL78/G24
      </td>
      <td style="text-align: center;"><a href="How-to-create-RL78-FreeRTOS-with-Smart-Configurator">Method using the Smart Configurator</a></td>
    </tr>
  </tbody>
</table>

✅ **Note**:  
Under the following conditions, the RL78 FreeRTOS kernel uses approx. 8 Kbytes of ROM and approx. 4 Kbytes of RAM.

* CC-RL compiler
  * Compiler options
    * `-Odefault`: Applied optimization is effective for both the object size and execution speed.
    * `-memory_model`: Automatically selected
    * `-far_rom`: Setting the near/far attribute for the ROM data specified by the memory model to far
  * Linker option
    * `-optimize=symbol_delete`: Deleting variables or functions not referred to even once

## Restrictions (RL78 FreeRTOS)

* Switching of register banks (the memory space for allocating general-purpose registers of the RL78 microcontroller) is not supported.
* [Interrupt nesting](https://www.freertos.org/Documentation/02-Kernel/03-Supported-devices/02-Customization) is not supported.
* Since task-switch requests are implemented by the software interrupt, **task switching is to be executed immediately after a task switch has been requested due to the specification**. This imposes the following restriction on the user application.
  * In an interrupt service routine (ISR), request a task switch (execute the `portYIELD_FROM_ISR` macro) in the last processing of the ISR.  
    For details on this restriction for the specification, refer to [Issue ticket #21](https://github.com/renesas/FreeRTOS-Kernel/issues/21#issuecomment-3684712111) of GitHub.
  * Do not request a task switch in a critical section.
* Caution should be taken when implementing the user application **if `near` pointers are being treated as 4-byte integers** by the CC-RL compiler.  
  For example, the following phenomenon occurs in `xTaskCreate()` because a `void *` type argument is always handled as a `near` pointer.
  * Phenomenon: The value specified in the argument `pvParameters` on the `xTaskCreate()` side does not match the value obtained by casting the argument `pvParameters` on the task-entry function side to a 4-byte integer.
  * Cause: Based on the specifications of memory allocation in the CC-RL compiler:
    * Since the arguments of a FreeRTOS API function are not designated specifically with the keyword `__far`, `void *` type arguments are always treated as 2-byte `near` pointers.
    * When the size of the near pointer is extended from 2 bytes to 4 bytes, the third byte from the least significant is set to `0x0f`.
    * For details on the specifications, refer to the following in the [CC-RL Compiler User's Manual](https://www.renesas.com/document/mat/cc-rl-compiler-users-manual).
      * Sub-section on “Relationship with near and far”
      * Sub-section on “Internal representation and value area of data”
      * Item on “Specifying memory allocation area (__near /__far)”
  * Countermeasure: In each task, incrementally cast the value of the argument `pvParameters` in order through “2-byte integer (int type)” to “4-byte integer (long type)”.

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
