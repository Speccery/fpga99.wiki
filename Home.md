Welcome to the fpga99 wiki!

This project is an offshoot of Stuart Conner's [TMS9995 breadboard computer](http://www.avjd51.dsl.pipex.com/tms9995_breadboard/tms9995_breadboard.htm).

Project [background](https://github.com/Speccery/fpga99/wiki/Project-background-and-history) discussion, how this came to be.

Currently being added: SD card interface.

It started as a straightforward copy of that design, the only difference being that I integrated all of the discrete logic into a GAL22V10D chip. I also added initially a TMS9901 parallel interface chip, as I was waiting for TMS9902 UART's to arrive. I got the board working with the firmware Stuart posted on his site. That was nice. I got in touch with Stuart to thank him for the design. He provided me with support on getting source code access to certain bits of code, and great support in general (thanks again Stuart!).
![GAL Version of the board](https://cloud.githubusercontent.com/assets/18168418/14378245/9721027a-fd7c-11e5-805b-a43b9fa9a31d.jpg)

Once I got the board working, I wanted to check what would be the operating voltage of the board. That was easy as I was powering the design off my lab power supply. To my big surprise the board worked at really low voltages, all the way down to about 3.4 volts. That was truly amazing, as these are old chips, something like 25 years old (I haven't checked the date codes for now).

Having this working on such low voltages, made me thing that I could directly attach the circuit to a modern day 3.3V chips. With that, I replaced the GAL with a Xilinx Spartan 6 board. The board I used is a low cost board I ordered from China via eBay. I was very pleased to get this working. 
![FPGA version of the board](https://cloud.githubusercontent.com/assets/18168418/14378241/9116f5f6-fd7c-11e5-8242-48ea98dcecea.JPG)

Stuart told me about a discussion on-going at the Vintage Computer forums, under the topic Powertran Cortex. I joined that [discussion](http://www.vcfed.org/forum/showthread.php?15580-Powertran-Cortex/page88), I have been blown away by that community: very knowledgable people, a great sense of community providing a lot of support. By the time I joined there were already 88 pages of discussion. A ton of information, including information about the mini-cortex board towards to end of the discussion at the time. I used that as a model and added a memory paging unit to the design, allowing the TMS9995 microprocessor to access the entire 512K SRAM and 256K FLASH memory on the board. I have also worked on a revised firmware ROM which includes at this point Stuart's EVMBUG (low level memory monitor program and debugger), Cortex Basic interpreter (using the MMU to have about 28K RAM available for programs) and Forth.

Below is a picture of the system running. This is not the latest version of the firmware, but this version is already using the paging unit in the FPGA to to enable copying the BASIC ROM (as required by the Cortex BASIC) and then paging out most of the ROM and paging in the BASIC in RAM instead. In the picture below the memory map has first 8K from ROM, followed by about 52K of RAM. Towards the end of the address space there are I/O registers as provided by the FPGA.

![Basic running on the board](https://cloud.githubusercontent.com/assets/18168418/14378250/a6f2ff32-fd7c-11e5-8263-1e995c783de3.png)