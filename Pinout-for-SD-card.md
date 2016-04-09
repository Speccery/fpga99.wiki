
## Under development
As of 2016-04-09 The SPI interface in the FPGA seems to work well. The SPI clock is 50MHZ/8 = 6.25MHz.

Firmware is under development. The goal is to be able to boot from FAT filesystem.

Below is the pinout of SD card using www.etteam.com SD breakout board.

Wiring done EP 2016-04-08

|SD PIN|FPGA PIN|FUNCTION|
|------|--------|--------|
| 1 | 87 | CS | 
| 2 | 88 | DI - Data to SD card |
| 5 | 84 | CLK |
| 7 | 85 | DO - Data out from SD|



Below is a first run from the firmware under development. Here the code reads the MBR into memory using option '3' and then returns back to menu. Going from there to EVMBUG allows one to see what was read. Data starts from offset 446 (>1BE) as it should! That is in memory at 85BE below.

![Screenshot of the first run](https://cloud.githubusercontent.com/assets/18168418/14403345/c836685c-fe5b-11e5-90d8-6440dfb85599.png)