# STM32 3.5 inch TFT-LCD Board
This board integrates a ILI9488 controller based, 3.5 inch **TFT LCD** with an **STM32F103VE** 100 pin microcontroller which runs at 72MHz and has 64KB RAM. This low cost and easily available microcontroller is very easy to use thanks to the ST's free ecosystem of HAL Libraries, CubeIDE and CubeMX. This board lets you easily develop and test LVGL based GUI applications in NO time!

> [!NOTE]
> Gerber files are included in the project. You can ZIP the Gerber folder and upload to sites like JLCPCB for instant fabrication.

![STM32 TFT LCD Board](./images/STM32-TFT-LCD-Board.jpg)

![STM32 TFT LCD Board Block Diagram](./images/stm32_lcd_board_blockdiagram.png)

In the above block diagram, the microcontroller is at the heart of the system. Connected to it are several peripherals and other required core circuit elements like crystal oscillators and voltage regulator.

The most important peripheral is the LCD Module which is connected with the microcontroller over 16-bit parallel interface using the FSMC block (flexible static memory controller). The LCD also has a backlight made using LEDs, it is connected to the PWM block of the microcontroller so that microcontroller can adjust its brightness. The LCD also has resistive touch screen which is interfaced using XPT2046 chip over SPI.

Then we have the NOR flash chip which provides additional non-volatile storage space for our system. This SPI NOR flash has 16MB storage which we can use to store additional assets like background images and icons. We also have a LED indicator which is connected to the CS line of the NOR flash IC. Whenever MCU pulls it low to access the flash, it will glow. This is useful during debugging and development phase.

After it we have a micro SD card slot where you can install a standard micro SD card. This will provide yet more storage to the board.

We also have some free IO header where you can connect additional peripherals to this board. This has two UARTs and one I2C port. They can also work as simple digital GPIO.


## What's on board?
![STM32F103 TFT LCD Board](./images/BackviewNumbered.jpg)

1. **Main microcontroller STM32F103VET6** - ARM Cortex M3, 72MHz, 512KB Flash and 64KB SRAM. Flexible static memory controller peripheral.
2. **25Q128 SPI NOR Flash** - Provide 16MB extra storage for assets like background image and icons.
3. **SD Card Slot** - For reading and writing data from external memory cards. Can be used to view pictures from card using FATFS middleware.
4. **Battery Backup** - For RTC(Real Time Clock) and Backup RAM memory of STM32F103. Keeps the clock running without main power supply. Use a 1220 type coin cell.
5. **Crystal Oscillators** - Provide clock for main CPU and the RTC.
6. **XPT2046** - Resistive touch screen controller.
7. **1117-3.3** - 3.3v Regulator IC to power all 3.3v chips including the LCD and its backlight.
8. **Debug Port (Serial Wire Debug SWD)** - Connect with ST-Link, download and debug code using STM32CubeIDE. 
9. **On/Off Switch** - Controls the main power supply of the board.
10. **DC Socket** - Main power input, please use 5V 1A DC power supply only! The plug should be center positive type.
11. **Free GPIO** - Attach external peripheral via I2C/UART or GPIO pins.

## Serial Wire Debug (SWD) Header

![SWD Header Pinout](./images/SWD.jpg)


## BOM (Bill of Materials)
| Designator                                                      | Comment         | Description                                                           | Quantity | PACKAGE                      |
| --------------------------------------------------------------- | --------------- | --------------------------------------------------------------------- | -------- | ---------------------------- |
| BT1                                                             | BS-1220-1       | CR1220 Coin Cell Holder SMD                                           | 1        |                              |
| C1                                                              | 470uF 25V       | SMD Aluminium Capacitor                                               | 1        | SMD ALUMINIUM CAPACITOR 8X10 |
| C2, C4                                                          | 10uF            | SMD Tantalum Capacitor Size A, 10uF 16V SMD Tantalum Capacitor Size A | 2        | SMD TAN A                    |
| C3, C5, C6, C7, C8, C9,<br>C10, C12, C13, C18, C19,<br>C20, C22 | 100nF           | SMD Ceramic Capacitor 0603 Package 10% 50v                            | 13       | SMD 0603                     |
| C11, C21                                                        | 1uF             | SMD Ceramic Capacitor 0603 Package 5% 50v                             | 2        | SMD 0603                     |
| C14, C15, C16, C17                                              | 22pF            | SMD Ceramic Capacitor 0603 Package 5% 50v                             | 4        | SMD 0603                     |
| CON1                                                            | FRC RA 10P      | 10 Pin FRC Connector Right Angled                                     | 1        |                              |
| CON2                                                            | MICRO_SD_CONN   |                                                                       | 1        |                              |
| CON3, CON4                                                      | USART           |                                                                       | 2        |                              |
| CON5                                                            | I2C             |                                                                       | 1        |                              |
| D1, D2, D3                                                      | SS14            | SMD Schottky Barrier Rectifier 1A VF=0.5                              | 3        | DO214                        |
| FB1                                                             | Ferrite Bead    | Ferrite Bead SMD 0603                                                 | 1        | SMD0603                      |
| J1                                                              | DC-JACK         | DC-JACK                                                               | 1        |                              |
| J2                                                              | BOOT            | Boot Jumpers for STM32 with 2 boot pins                               | 1        |                              |
| LCD1                                                            | TFT LCD 480X320 | 3.5 Inch TFT LCD 480x320, ILI9486L/ILI9488 Controller Based           | 1        |                              |
| LD1                                                             | AG_TH_LED_5R    | 5 MM Round Type Through Hole LED                                      | 1        |                              |
| LD2, LD3, LD4                                                   | LED             | SMD LED Size 0603                                                     | 3        | SMD 0603                     |
| R1, R5, R8, R9                                                  | 330R            | Surface Mount Chip Resistor 1% 0603 Size                              | 4        | SMD 0603                     |
| R2, R10, R18                                                    | 4.7K            | Surface Mount Chip Resistor 1% 0603 Size                              | 3        | SMD 0603                     |
| R3, R4                                                          | 10K             | Surface Mount Chip Resistor 1% 0603 Size                              | 2        | SMD 0603                     |
| R6, R7, R11                                                     | 47K             | Surface Mount Chip Resistor 1% 0603 Size                              | 3        | SMD 0603                     |
| R12, R13, R14, R15                                              | 2R              | Surface Mount Chip Resistor 1% 0603 Size                              | 4         | SMD 0603                             |
| R16, R17 (NO MOUNT)                                             | 2R              | Surface Mount Chip Resistor 1% 0603 Size                              | 2        | SMD 0603                     |
| SW1                                                             | SK12F14         | Slide Switch, 1P2T PCB Mount, Right Angled                            | 1        |                              |
| SW2                                                             | TACTILE SW-6X6  | SWITCH TACTILE SPST-NO 0.05A 12V                                      | 1        |                              |
| T1, T2                                                          | S8050           | Transistor SMD SOT23 500ma                                            | 2        | SOT-23                       |
| U1                                                              | LM1117          | IC REG LIN 3.3V 800MA SOT223-4                                        | 1        |  SOT-223                            |
| U2                                                              | STM32F103VET6   | 100 PIN ARM Cortex M3 Microcontroller 72MHz,64KB RAM, 512KB Flash     | 1        | LQFP100                      |
| U3                                                              | W25Q128JV       | SPI NOR Flash Memory                                                  | 1        |                              |
| U4                                                              | XPT2046         | 4-Wire Resistive Touch Screen Controller                              | 1        | TSSOP16                      |
| Y1                                                              | 8MHz            | SMD Crystal 5032 size 2 pads                                          | 1        | SMD Crystal Size 5032        |
| Y2                                                              | 32.768KHz       | SMD Crystal 3215 size 2 pads, EPSON                                   | 1        | SMD Crystal Size 3215        |


## Schematic (Circuit Diagram)

[Download STM32 LCD Board Schematic in PDF](TFT3.5IN_480X320_STM32F103VE_100PIN.pdf)

## Development Support

Developers can start building applications on this board with minimal effort using ST's free software ecosystem. Install STM32CubeIDE (v2.1 or later), import the sample project from the GitHub repository, and build and flash it to the target.
STM32CubeIDE includes an integrated GNU C/C++ toolchain, on-chip debugger, and project configuration utilities. The preconfigured sample project provides:

* Drivers: TFT LCD driver (ILI9488) and touchscreen controller driver.
* Middleware: Pre-integrated LVGL graphics library and FreeRTOS.
* Peripherals: FSMC configured for the LCD bus and SPI configured for the touchscreen controller.

With board bring-up handled, developers can implement UI screens directly using LVGL widgets-either by writing C code or by exporting code from EEZ Studio or SquareLine Studio.

Firmware Template

![eXtreme Logo](images/logo_extreme.png)

[https://github.com/avinash-gupta-in/stm32-tft-lcd-board-3.5in-ili9488-firmware-template](https://github.com/avinash-gupta-in/stm32-tft-lcd-board-3.5in-ili9488-firmware-template)

![Squareline Studio Logo](images/logo_square_line.webp)

[https://squareline.io/](https://squareline.io/)

EEZ Studio (Freeware!)

![EEZ Studio Logo](/images/EEZ-web-logo-new.png)

[https://www.envox.eu/studio/studio-introduction](https://www.envox.eu/studio/studio-introduction)


## TFT LCD Datasheet (PDF)
[SPEC-Z350IT002](SPEC-Z350IT002.pdf)

Buy Bare LCD from
https://www.alibaba.com/product-detail/3-5-Inch-TFT-LCD-Screen_1601564332014.html

## Full Tutorial Series on Youtube
[![alt text](images/Hardware-Intro.webp)](https://www.youtube.com/watch?v=LLNzwDTVduQ)

## Complete Documentation
[Online documentation](https://docs.extremeelectronics.co.in/docs/stm32-tft-3.5)