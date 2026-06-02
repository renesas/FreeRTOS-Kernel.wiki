# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home.md) / [ホーム](ホーム.md) に戻る
* The Japanese page is here: [補足情報](補足情報.md)

---

This page provides supplementary information and tips about tools that work with FreeRTOS.

## SC (Smart Configurator)

### Reference

* Official web page: [Smart Configurator](https://www.renesas.com/en/software-tool/smart-configurator)
* Manual: e<sup>2</sup> studio help page  
  Menu bar [Help] - [Help Contents] - [e<sup>2</sup> studio User Guide] - [Building Projects] - [Smart Configurator]
  * **SC feature manual for FreeRTOS**: In the above [Smart Configurator] - [RTOS] - [FreeRTOS]

### SC's code generation feature

SC provides a "code generation" feature that reflects GUI settings into source files.  
On the other hand, if you manually edit files that are subject to code generation and then run SC code generation, **your manual changes may be overwritten by the SC settings. This can occur not only when the user manually runs code generation, but also when code generation is automatically executed during build or other operations.**

#### Notes when editing FreeRTOSConfig.h manually

In FreeRTOS projects created using the project generation (PG) feature (For reference: [About RX FreeRTOS](About-RX-FreeRTOS.md)), configuration macros in `FreeRTOSConfig.h` can be set and updated through the SC GUI and code generation feature.  
Therefore, if you manually edit `FreeRTOSConfig.h` and change configuration macros, there is a risk of being overwritten as described above in [SC (Smart Configurator)](#sc-smart-configurator).  

For this reason, if you want to permanently change settings managed by SC manually, we recommend defining the macros through compiler options instead of editing `FreeRTOSConfig.h` manually.

##### Workaround

1. Remove the definition of the configuration macro you want to change from `FreeRTOSConfig.h`.
2. Define the target macro and its value in the compiler options.  
   It is convenient to configure this from the build options screen in e<sup>2</sup> studio.

* Example compiler options
  * CC-RX: `-define=<macro_name>[=<string>]`
  * GCC for RX: `-D <macro_name>[=<string>]`
