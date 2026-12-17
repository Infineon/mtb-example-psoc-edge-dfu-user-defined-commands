# PSOC&trade; Edge MCU: DFU user-defined commands

This code example demonstrates how to utilize Infineon's Device Firmware Update (DFU) middleware (MW) to send DFU user-defined commands over a serial interface, such as UART, SPI, or I2C. The host (typically a PC) running the DFU Host Tool establishes a connection to the target device and sends a series of user-defined commands to the device. Once the application receives the command, if the command belongs to the range of user-defined commands, the DFU MW calls the user-defined command handler registered by the application.

>**Note:** This code example only demonstrates the SPI interface for DFU. See other DFU code examples for different interfaces.

This code example has a three project structure: CM33 secure, CM33 non-secure, and CM55 projects. All three projects are programmed to the external QSPI flash and executed in Execute in Place (XIP) mode. Extended boot launches the CM33 secure project from a fixed location in the external flash, which then configures the protection settings and launches the CM33 non-secure application, which is responsible for DFU operations. Additionally, CM33 non-secure application enables CM55 CPU and launches the CM55 application.

[View this README on GitHub.](https://github.com/Infineon/mtb-example-psoc-edge-dfu-user-defined-commands)

[Provide feedback on this code example.](https://yourvoice.infineon.com/jfe/form/SV_1NTns53sK2yiljn?Q_EED=eyJVbmlxdWUgRG9jIElkIjoiQ0UyNDA0MzciLCJTcGVjIE51bWJlciI6IjAwMi00MDQzNyIsIkRvYyBUaXRsZSI6IlBTT0MmdHJhZGU7IEVkZ2UgTUNVOiBERlUgdXNlci1kZWZpbmVkIGNvbW1hbmRzIiwicmlkIjoibWFuYW4uamFpbkBpbmZpbmVvbi5jb20iLCJEb2MgdmVyc2lvbiI6IjIuMi4wIiwiRG9jIExhbmd1YWdlIjoiRW5nbGlzaCIsIkRvYyBEaXZpc2lvbiI6Ik1DRCIsIkRvYyBCVSI6IklDVyIsIkRvYyBGYW1pbHkiOiJQU09DIn0=)

See the [Design and implementation](docs/design_and_implementation.md) for the functional description of this code example.


## Requirements

- [ModusToolbox&trade;](https://www.infineon.com/modustoolbox) v3.7 or later (tested with v3.9)
- Board support package (BSP) minimum required version: 1.0.0
- Programming language: C
- Associated parts: All [PSOC&trade; Edge MCU](https://www.infineon.com/products/microcontroller/32-bit-psoc-arm-cortex/32-bit-psoc-edge-arm) parts


## Supported toolchains (make variable 'TOOLCHAIN')

- GNU Arm&reg; Embedded Compiler v14.2.1 (`GCC_ARM`) – Default value of `TOOLCHAIN`
- Arm&reg; Compiler v6.22 (`ARM`)
- IAR C/C++ Compiler v9.70.4 (`IAR`)
- Arm&reg; Toolchain for Embedded v22.1 (`LLVM_ARM`)


## Supported kits (make variable 'TARGET')

- [PSOC&trade; Edge E84 Evaluation Kit](https://www.infineon.com/KIT_PSE84_EVAL) (`KIT_PSE84_EVAL_EPC2`) – Default value of `TARGET`
- [PSOC&trade; Edge E84 Evaluation Kit](https://www.infineon.com/KIT_PSE84_EVAL) (`KIT_PSE84_EVAL_EPC4`)
- [PSOC&trade; Edge E846 Evaluation Kit](https://www.infineon.com/KIT_PSE846_EVAL) (`KIT_PSE846_EVAL_EPC2`)


## Hardware setup

This example uses the board's default configuration. See the kit user guide to ensure that the board is configured correctly.

1. Ensure the following jumper and pin configurations on the board:
    - Boot SW Pin (P17.6) is in the HIGH/ON position
    - J20 and J21 is in the tristate/not connected (NC) position (for the PSOC&trade; Edge E84 Evaluation Kit)
    - All SW8 DIP switches in OFF position (for the PSOC&trade; Edge E846 Evaluation Kit)

2. **Serial communication pin connections** <br>
   This CE uses SPI DFU transport by default; make the following connections required for SPI interface:

    - Connect SERIAL_INT3 PIN on EVK to SCLK (Pin 3) of MiniProg4
    - Connect SERIAL_INT2 PIN on EVK to MOSI (Pin 7) of MiniProg4
    - Connect SERIAL_INT1 PIN on EVK to MISO (Pin 9) of MiniProg4
    - Connect SERIAL_INT0 PIN on EVK to SS (Pin 5) of MiniProg4
    - Make the required VDD (1.8 V) and GND connections 

    **Table 1** and **Figure 1** provide details on how to make the connections if you want to use another interface. This example uses SPI as the default interface

    **Figure 1. Sample interface connection**

    ![](images/serial-interface.png)

    **Table 1 : Serial interface connection**
    
     Interface | Signal (MiniProg4 pins) | EVK pins
    ---------- | ----------------------- | --------
    UART       | RX <br> TX              | SERIAL_INT3 <br> SERIAL_INT2
    I2C        | SCL <br> SDA            | SERIAL_INT3 <br> SERIAL_INT2
    SPI | MOSI <br> SCLK <br> SS <br> MISO | SERIAL_INT2 <br> SERIAL_INT3 <br> SERIAL_INT0 <br> SERIAL_INT1

<br>

3. Connect KitProg3 (on-board EVK) to the PC.

    While both KitProg3 and MiniProg4 (external) has to be connected to the PC. However, do not connect the MiniProg4 USB to the host PC just yet – until you are instructed to do so later in this README.
    
     The following figure shows the sample harware connection required for the example:

    **Figure 2. Sample hardware connection**

    ![](images/serial_hw_conn.png)


## Software setup

See the [ModusToolbox&trade; tools package installation guide](https://www.infineon.com/ModusToolboxInstallguide) for information about installing and configuring the tools package.

Install a terminal emulator if you do not have one. Instructions in this document use [Tera Term](https://teratermproject.github.io/index-en.html).

This example requires no additional software or tools.


## Operation

See [Using the code example](docs/using_the_code_example.md) for instructions on creating a project, opening it in various supported IDEs, and performing tasks, such as building, programming, and debugging the application within the respective IDEs.

1. Connect the board to your PC using the provided USB cable through the KitProg3 USB connector

2. Open a terminal program and select the KitProg3 COM port. Set the serial port parameters to 8N1 and 115200 baud

3. After programming, the application starts automatically. Confirm that "PSOC Edge MCU: DFU User-defined Commands Demonstration" is displayed on the UART terminal

   **Figure 1. Terminal output on program startup**

    ![](images/boot.png)

4. Confirm that the kit User LED1 blinks at approximately 1 Hz. This means that the application is booted successfully and ready to receive DFU commands. Refer below steps to perform DFU operations.

    1. Ensure instructions in [**Hardware Setup**](#hardware-setup) section are followed and connect the MinProg4 USB to the PC

    2. Send commands to the device using either the DFU Host Tool GUI or CLI:

        <details><summary><b>Using DFU Host Tool GUI</b></summary>

        1. Open *dfuh-tool.exe* located at *[install-path]/ModusToolbox/tools_3.7/dfuh-tool*
        2. Select *Workspace/[CodeExampleName]/Commands.mtbdfu* as the input file to the DFU host tool
        3. Select the SPI interface and update the configuration as per the [Serial Interface Configuration](docs/design_and_implementation.md#serial-interface-configuration) section in **Design and Implementation**
        4. Click on the **Execute** button; see **Figure 3** for reference

            **Figure 3. DFU Host Tool GUI**

            ![](images/gui.png)

        </details>

        <details><summary><b>Using DFU Host Tool CLI</b></summary>

        1. Open the modus-shell terminal and move to DFU Host Tool directory (*[install-path]/ModusToolbox/tools_3.7/dfuh-tool*)
        2. Execute the following DFU CLI command from the Host Tool directory in the shell terminal:

            ```
            dfuh-cli.exe --custom-command path-to-mtbdfu-file --hwid Probe-id/COM Port  --interface-params 
            ```

            For example, to use SPI interface, use:

            ```
            dfuh-cli.exe --custom-command  `<Workspace>/<CodeExampleName>`/Commands.mtbdfu --hwid MiniProg4-151D0D2303210400 --spi-clockspeed 1.0 --spi-mode 0
            ```

            **Figure 4. Console output of DFU Host Tool CLI**

            ![](images/cli.png)

            > **Note:** 
            > 1. The command above is given for the default Interface (SPI) configurations, change the command as required for other interface/configurations
            > 2. See [DFU Host Tool for ModusToolbox User Guide](https://www.infineon.com/ModusToolboxDFUHostTool) for details

        </details>

    3. See **Figure 5** for the terminal output of the custom commands execution

        - **First command (0xFC):** The device toggles `GPIO 10.6`, which is connected to User LED2 on PSOC&trade; Edge EVK. Check that LED2 is turned on if it was off before the command execution
        - **Second command (0xFF):** The device reads `4` bytes from address `0x60340400` and sends it as a response back to the tool. DFU Host tool can not display the response received, but the response is captured (elaborated in the following step)

        **Figure 5. Terminal output of command execution**

        ![](images/cc_execution.png)

   4. Custom commands response received by the DFU Host Tool is captured as per the command in *[install-path]/ModusToolbox/tools_3.7/dfuh-tool/Response.txt* file. **Figure 6** shows the response for the above commands sent to the device
        
        To change the response capture file name and path, update the `outFile` field in the *Commands.mtbdfu* file for each command

        **Figure 6. Device response captured by the Host Tool for custom commands**

        ![](images/response.png)


## Related resources

Resources  | Links
-----------|----------------------------------
Application notes  | [AN235935](https://www.infineon.com/AN235935) – Getting started with PSOC&trade; Edge E8 MCU on ModusToolbox&trade; software
Code examples  | [Using ModusToolbox&trade;](https://github.com/Infineon/Code-Examples-for-ModusToolbox-Software) on GitHub
Device documentation | [PSOC&trade; Edge MCU datasheet](https://www.infineon.com/products/microcontroller/32-bit-psoc-arm-cortex/32-bit-psoc-edge-arm#documents) <br> [PSOC&trade; Edge MCU reference manuals](https://www.infineon.com/products/microcontroller/32-bit-psoc-arm-cortex/32-bit-psoc-edge-arm#documents)
Development kits | Select your kits from the [Evaluation board finder](https://www.infineon.com/cms/en/design-support/finder-selection-tools/product-finder/evaluation-board)
Libraries  | [mtb-dsl-pse8xxgp](https://github.com/Infineon/mtb-dsl-pse8xxgp) – Device support library for PSE8XXGP <br> [mtb-dsl-pse8x6](https://github.com/Infineon/mtb-dsl-pse8x6) – Device support library for PSE8X6 <br> [retarget-io](https://github.com/Infineon/retarget-io) – Utility library to retarget STDIO messages to a UART port <br> [DFU](https://github.com/Infineon/dfu) – Device Firmware Update Middleware (DFU MW)
Tools  | [ModusToolbox&trade;](https://www.infineon.com/modustoolbox) – ModusToolbox&trade; software is a collection of easy-to-use libraries and tools enabling rapid development with Infineon MCUs for applications ranging from wireless and cloud-connected systems, edge AI/ML, embedded sense and control, to wired USB connectivity using PSOC&trade; Industrial/IoT MCUs, AIROC&trade; Wi-Fi and Bluetooth&reg; connectivity devices, XMC&trade; Industrial MCUs, and EZ-USB&trade;/EZ-PD&trade; wired connectivity controllers. ModusToolbox&trade; incorporates a comprehensive set of BSPs, HAL, libraries, configuration tools, and provides support for industry-standard IDEs to fast-track your embedded application development

<br>


## Other resources

Infineon provides a wealth of data at [www.infineon.com](https://www.infineon.com) to help you select the right device, and quickly and effectively integrate it into your design.


## Document history

Document title: *CE240437* – *PSOC&trade; Edge MCU: DFU user-defined commands*

 Version | Description of change
 ------- | ---------------------
 1.x.0   | New code example <br> Early access release
 2.0.0   | GitHub release
 2.0.1   | Updated .gitignore file
 2.1.0   | Updated design files to fix ModusToolbox&trade; v3.7 build warnings
 2.2.0   | Added support for KIT_PSE846_EVAL_EPC2
<br>


All referenced product or service names and trademarks are the property of their respective owners.

The Bluetooth&reg; word mark and logos are registered trademarks owned by Bluetooth SIG, Inc., and any use of such marks by Infineon is under license.

PSOC&trade;, formerly known as PSoC&trade;, is a trademark of Infineon Technologies. Any references to PSoC&trade; in this document or others shall be deemed to refer to PSOC&trade;.

---------------------------------------------------------

(c) 2023-2026, Infineon Technologies AG, or an affiliate of Infineon Technologies AG. All rights reserved.
This software, associated documentation and materials ("Software") is owned by Infineon Technologies AG or one of its affiliates ("Infineon") and is protected by and subject to worldwide patent protection, worldwide copyright laws, and international treaty provisions. Therefore, you may use this Software only as provided in the license agreement accompanying the software package from which you obtained this Software. If no license agreement applies, then any use, reproduction, modification, translation, or compilation of this Software is prohibited without the express written permission of Infineon.
<br>
Disclaimer: UNLESS OTHERWISE EXPRESSLY AGREED WITH INFINEON, THIS SOFTWARE IS PROVIDED AS-IS, WITH NO WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, ALL WARRANTIES OF NON-INFRINGEMENT OF THIRD-PARTY RIGHTS AND IMPLIED WARRANTIES SUCH AS WARRANTIES OF FITNESS FOR A SPECIFIC USE/PURPOSE OR MERCHANTABILITY. Infineon reserves the right to make changes to the Software without notice. You are responsible for properly designing, programming, and testing the functionality and safety of your intended application of the Software, as well as complying with any legal requirements related to its use. Infineon does not guarantee that the Software will be free from intrusion, data theft or loss, or other breaches (“Security Breaches”), and Infineon shall have no liability arising out of any Security Breaches. Unless otherwise explicitly approved by Infineon, the Software may not be used in any application where a failure of the Product or any consequences of the use thereof can reasonably be expected to result in personal injury.
