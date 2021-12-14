# Things to prepare
* Indispensable
    * RX72N Envision Kit × 1 unit
    * USB cable (USB Micro-B --- USB Type A) × 1 
    * Windows PC × 1 unit
        * Tools to be installed in Windows PC 
            * [e2 studio 2021-10](https://www.renesas.com/products/software-tools/tools/ide/e2studio.html)
            * [CC-RX](https://www.renesas.com/products/software-tools/tools/compiler-assembler/compiler-package-for-rx-family.html) V3.03 or later

# Boot e2 studio to generate new project
* File -> New -> Project
    * Wizard -> C/C++ -> C/C++ Project -> Next
        * All -> Renesas CC-RX C/C++ Executable Projecta
            * Project name = Input rx72n_envision_kit  -> Next
                * Toolchain Settings
                    * RTOS -> FreeRTOS(Kernel Only)
                    * If nothing is displayed in RTOS Version, obtain RTOS package form "Manage RTOS Versions..." link
                * Device Settings 
                    * Target Board -> EnvisionRX72N
                        * When EnvisionRX72N can be selected：Target device is automatically selected.
                        * When EnvisionRX72N can not be selected：Target device is not automatically selected
                            * In this case, select Download Additional Boards to download EnvisionRX72N
                            * Enable to install BDF during new project generation, too.
                * Configuration -> Generate Hardware Debug configuration -> E2 Lite (RX) -> Next
                    * Check "use Smart Configurator" -> Exit

# Perform setting with Smart Configurator
<!--
* ★Future improvement★ In tandem with BDF The setting will be unnecessary in e2 studio 2020-xx (Future version) （necessary before e2 studio 2020-07）
-->
1. Press ```Clock```tab on the bottom of SC
2. By changing the values of check box and pulldown menu, perform clock setting
  * <img src="data/022_e2_studio_sc1.png">
3. Check build error（Not required but recommended）
   1.  Execute ```Generate code``` temporarily, and skeleton program according to the content which is set with SC is outputted.
   2.  Execute the build of project, and check that an error is not displayed on the console.
          In the case of * e2 studio ,execute ```Project``` -> ```Build all``` on the top screen of e2 studio to build.

# By using FreeRTOS task and generating 0.1 second cycle interrupt, turn on and off the LED in 0.1 second cycle.
## Register task with Smart Configurator to generate code
* <img src="data/056_e2_studio_sc.png">
    * Press "component" tab on the lower part of Smart Configurator screen
    * Select FreeRTOS_Object -> Task
    * Enter led_task on Task Code and Task Name
    * Generate code

## After 0.1 second waiting state, add code to turn on and off LED in LED task (led_task.c)
* Use a function called vTaskDelay() which creates waiting state.
    * An argument is waiting time of which resolution is TimeTick=1ms of FreeRTOS
    * By specifying 100, you can create 100ms or 0.1 second waiting state.

```c++ led_task.c
#include "task_function.h"
/* Start user code for import. Do not edit comment generated here */
#include "platform.h"
/* End user code. Do not edit comment generated here */

void led_task(void * pvParameters)
{
/* Start user code for function. Do not edit comment generated here */
	PORT4.PDR.BYTE = 1;	/* Originally should be set with Smart Configurator (★Require improvement) */
	while(1)
	{
		vTaskDelay(100);
		if(PORT4.PIDR.BIT.B0 == 1)
		{
			PORT4.PODR.BIT.B0 = 0;
		}
		else
		{
			PORT4.PODR.BIT.B0 = 1;
		}
	}
/* End user code. Do not edit comment generated here */
}
/* Start user code for other. Do not edit comment generated here */
/* End user code. Do not edit comment generated here */
```

## Create waiting state to pass control to OS during infinite loop in main task (rx72n_envision_kit.c)
* Main task is registered with priority "3"
*  LED task is registered with priority"1" 
* The larger number has higher priority 
* Since program counter is not passed to LED task in this state, LED control does not operate.
* Accordingly, creates waiting state to pass control to OS during infinite loop as shown below.

```c++ rx72n_envision_kit.c
#include "FreeRTOS.h"
#include "task.h"

void main_task(void *pvParameters)
{

	/* Create all other application tasks here */

	while(1)
	{
		vTaskDelay(10);
	}

	vTaskDelete(NULL);

}
```

### Reference
* What would happen when the priority is the same among multiple tasks?
    * FreeRTOS has a configuration to select the mechanism of scheduler. 
    * Dfault is  "Preemptive" valid.
    * In this case, in the case where a task with the same priority exists, when TimeTick=1ms of FreeRTOS passes or a task under execution ends, shifts to another task with the same priority.

## Adjust heap capacity
* If increases resources such as task, necessary heap memory also increases.
* FreeRTOS can set heap memory
    * Firstly, check an estimated value of heap calculated by Smart Configurator.
        * <img src="data/057_e2_studio_sc.png">
        * Estimated at 5856byte(s) for Total For Heap Usage
    * Next, set the heap value of FreeRTOS with Smart Configurator
        * <img src="data/058_e2_studio_sc.png">
        * Enter a value with some room for an estimated value. In this example enter 8 (8KB setting value)
        * If executes with insufficient heap, infinite loop occurs with vApplicationMallocFailedHook()

## Debugger setting
* Turn off SW1-2 of RX72N Envision Kit (on the lower part of the board)
    * <img src="data/017_board_sw1.jpg">
* Next, download the firmware which build is performed on in RX72N and execute.
    * Check that rx72n_envision_kit Hardware Debug is selected with Configuration pull down menu on the top of e2 studio screen.
    * Press the gear icon on the right
        * Check that Debugger -> Debug hardware -> E2 Lite(RX) is selected.
        * Debugger -> Connection Settings
            * Change to Main・Clock・Source -> EXTAL 
            * EXTAL frequency [MHz] -> Change to 16.0000 
            * Change to Operation frequency [MHz] -> 240 
            * Change to Connection type -> Fine 
            * Change to Supply power from emulator (MAX 200mA) -> No 
    * ★Future improvement★ Automate the debugger setting, by matching to BDF.

# Check operation
* Press insect icon on the top of e2 studio screen to download the firmware in RX72N.
* Press the icon of playback button on the top of e2 studio screen to execute the firmware.
    * It breaks once in main(), then press the icon of playback button again.
* Check that blue LED(around the center of the board/lower right of RX72N) turn on and off in 0.1 second cycle.
