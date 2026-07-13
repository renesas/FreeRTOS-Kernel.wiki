# Renesas/FreeRTOS-Kernel wiki

* Return to [Home](Home) / [ホーム](ホーム) に戻る
* The Japanese page is here: [RX FreeRTOSの作成方法](RX-FreeRTOSの作成方法)

---

## Introduction

* This page shows how to create **FreeRTOS (Kernel only)** projects for RX family microcontrollers in e<sup>2</sup> studio.
* e<sup>2</sup> studio is an Eclipse-based integrated development environment (IDE) for Renesas MCUs.  
  FreeRTOS (Kernel only) projects can be created using e<sup>2</sup> studio's “Create New Project” <sup>(referred as ProjectGeneration (**PG**) henceforth)</sup> function.  

Please visit the [Renesas website](https://www.renesas.com/en/software-tool/e-studio) to download the latest e<sup>2</sup> studio.

### Confirmed Operation Environment

| Item                               | Contents                                |
|------------------------------------|-----------------------------------------|
| Integrated development environment | e<sup>2</sup> studio 2024-07            |
| C compiler                         | CC-RX V3.06.00 <br> GCC-RX 8.3.0.202311 |

## Create FreeRTOS (Kernel only) project in e<sup>2</sup> studio

1. Launch e<sup>2</sup> studio from the start menu and specify the workspace location.  
   ![image](https://github.com/user-attachments/assets/5bc1a2c0-280d-45b6-a021-5b0166cb7d42)

   * _(Note1: If you checked "Use this as the default and do not ask again" previously, this window will not appear.)_  
   * _(Note2: Due to the limitation of e<sup>2</sup> studio, the full pathname of your workspace location must not exceed 35 characters.  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the pathname exceeds 35 characters, build error will occur when building the project.)_

2. From e<sup>2</sup> studio menu, select `File` > `New` > `Renesas C/C++ Project` > `Renesas RX`.  
   ![image](https://github.com/user-attachments/assets/5fe8ab90-f606-4e39-b317-ae10afbdf3a0)

3. Select the preferred compiler and click Next.
   * GCC: Select "GCC for Renesas RX C/C++ Executable Project"
   * CC-RX: Select "Renesas CC-RX C/C++ Executable Project"

   ![image](https://github.com/user-attachments/assets/353bb0e8-5c42-474d-89b4-5f33b9cdbe17)

4. Enter your preferred project name and click Next.  
   ![image](https://github.com/user-attachments/assets/071b69da-66d2-4e3d-a83b-9e31f5074c80)

5. Select FreeRTOS(Kernel only) in "RTOS" drop-down list.
   * _(Note1: `FreeRTOS (with IoT libraries)` and `FreeRTOS (with IoT libraries)(deprecated structure)` are projects which communicates with  [AWS IoT Core](https://aws.amazon.com/iot-core/) using [FreeRTOS AWS IoT libraries](https://www.freertos.org/Documentation/03-Libraries/01-Library-overview/03-LTS-libraries/01-LTS-libraries).)_

   ![image](https://github.com/user-attachments/assets/e74f1dca-9bba-48f5-8cf8-e31d69f70778)

6. <details open>
   <summary><i>If you have downloaded a FreeRTOS(Kernel-only) software package previously, please skip to Step7.</i></summary>

   1. Click "Manage RTOS Versions"  
      ![image](https://github.com/user-attachments/assets/313b4de3-c30c-425a-9116-81d7735e6269)

   1. Modify the FreeRTOS package download path.  
      A long path will result in build error, so click "Browse" and specify a short path (e.g: `C:\rtos`).  
      ![image](https://github.com/user-attachments/assets/e84698a3-8b33-4904-b256-5f8681a62d51)
   </details>

7. Download and select **v10.4.3-rx-1.0.10 (or later)**.

8. In "Device Settings", select your preferred microcontroller in `Target Board`/`Target Device` drop-down list.  
   Then, configure "Bank Mode", and "Hardware Debug Configuration" to match with your microcontroller configuration.
   * _(Note1: If you selected a "custom" target device, please configure pin setting, clock setting, and Hardware Debug configuration accordingly.)_
   * _(Note2: If you do not see your preferred microcontroller in the "Target Board" drop-down list, please click "Download additional boards...")_

   ![image](https://github.com/user-attachments/assets/b2fe9c42-44cd-4961-9008-d6eaacecd65a)

9. Click Next > Finish.  
   The FreeRTOS (Kernel-only) project is created successfully.  
   (If the "Editors available on the Marketplace" dialog box appears, click Cancel to dismiss it.)

## Project description

The FreeRTOS (Kernel-only) project created with PG process is a skeleton project, consisting only the FreeRTOS Kernel and corresponding portable code.  
This project can be further configured and customized to fit your use case using Smart Configurator.  
You can find detailed explanations on various API functions by accessing the [FreeRTOS documentation](https://www.freertos.org/Documentation/00-Overview).

## How to configure the generated project

* This section explains how to configure **FreeRTOS (Kernel only)** PG project using Smart Configurator.
* In this example, we will show:
  * How to configure `configMAX_SYSCALL_INTERRUPT_PRIORITY` config.
  * How to create a new task.

<details open>
<summary><i><b>To configure FreeRTOS Kernel configuration.</b></i></summary>

1. In the PG project workspace, open the scfg file to start Smart Configurator.  
   ![image](https://github.com/user-attachments/assets/5959e5e5-c6e2-4157-9295-8de6811365c9)

2. In the Components tab, select "FreeRTOS_Kernel" component.  
   ![image](https://github.com/user-attachments/assets/ec67819c-265e-455d-ba7d-ada64815dce3)

3. In the "Configure" panel, locate "Maximum syscall interrupt priority".  
   Then, change its value from `4` → `5`.  
   ![image](https://github.com/user-attachments/assets/ed7eb882-4492-4902-96fd-d12cb55d250b)

4. Click "Generate Code".  
   ![image](https://github.com/user-attachments/assets/2208a9bb-a372-4c87-bbe1-93f904055407)

5. Check that the related configuration file (`FreeRTOSConfig.h`) is updated.  
   ![image](https://github.com/user-attachments/assets/19ec443c-b2f0-4752-b3c4-8f6298a82d35)

</details>

<details open>
<summary><i><b>To create a new task.</b></i></summary>

1. In the PG project workspace, open the scfg file to start Smart Configurator.  
   ![image](https://github.com/user-attachments/assets/5959e5e5-c6e2-4157-9295-8de6811365c9)

2. In the Components tab, select "FreeRTOS_Object" component.  
   ![image](https://github.com/user-attachments/assets/93b9b49c-59e6-4219-8938-a9379d9422c6)

3. In the "Configure" panel > "Tasks" tab, click the "+" icon to add a new task.  
   ![image](https://github.com/user-attachments/assets/b134618f-698b-4707-9cb8-23713ca0e6f5)

4. Click "Generate Code".  
   ![image](https://github.com/user-attachments/assets/b7283bf4-d473-4ea2-a223-70e9c7464ab1)

5. Check that the source code of the newly created task is generated.  
   ![image](https://github.com/user-attachments/assets/5fe2f949-1d4e-4676-886e-714abbfe3c6a)

</details>
<br>

**For more information, visit [FAQ](FAQ)**
