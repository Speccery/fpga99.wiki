Welcome to the fpga99 wiki!

This project is an offshoot of Stuart Conner's [TMS9995 breadboard computer](http://www.avjd51.dsl.pipex.com/tms9995_breadboard/tms9995_breadboard.htm).

Basically this is a breadboard having the following:
* TMS9995 microprocessor running from a 12MHz crystal (3MHz machine cycles)
* 512K SRAM AS6C4008-55PCN
* 256K FLASH ROM Pm29F002T
* TMS9901 parallel IO port and interrupt controller
* TMS9902 UART
All of the above is wired to a basic Xilinx Spartan 6 FPGA board, featuring XC6SLX9 FPGA and FTDI FT232R UART to USB chip.

Project [background](https://github.com/Speccery/fpga99/wiki/Project-background-and-history) discussion, how this came to be. The background also has some pictures of the mess of wires this thing is.

Currently being added: [SD card interface](https://github.com/Speccery/fpga99/wiki/Pinout-for-SD-card).

### Memory map after reset

### CRU IO Map
|Address range|Device|
|-------------|------|
|0000..003F|TMS9902 UART|
|0040..007F|TMS9901|
|0140..0147|Memory control register in the FPGA, "flag_reg"|

flag_reg.
* Bit 0 (CRU 140) when zero, the first 32K of address space is occupied by bottom 32K of ROM.
* Bit 1 (CRU 141) when one, enables memory paging functions of the FPGA.
Both bits are zero after reset.
