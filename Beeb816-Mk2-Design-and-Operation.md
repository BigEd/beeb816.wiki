Beeb816 Memory Map

In Beeb816 mode the board can take either a 128KByte or a 512KByte SRAM. The memory map of the resulting system is as follows

```          
               ______________________
   `FF_FFFFh  |   HIMEM RAM          |
             `:                      :
             `:                      :
   `C0_0000h  |______________________|  Memory accesses in this area may run at`
   `Bx_FFFFh  |   HIMEM IO Space     |  higher speed.`
             `:                      :
             `:                      :
   `8x_0000h  |______________________|  ______________
   `0F_FFFFh  |                      | `
             `:   unused             :`
   `01_0000h  :                      :`
             `|______________________|  All memory access in this area MUST`
   `00_FFFFh  |                      |  run locked to the host clock`
             `:   Host (6502)        :`
             `:   memory space       :`
   `00_0000h  |______________________|`

```

The memory map keeps the address decoding resonably simple to reduce the CPLD resources required and to run at speed in native 65816 mode.

* all HIMEM (LOMEM) accesses are detected by ADDR<23> being set (reset)
* HIMEM IO accesses are detected by ADDR<23:22> = 0b10
* HIMEM memory accesses are detected by ADDR<23:22>= 0b11
* When 128KB RAM is fitted, it appears aliassed at every 128KB block starting at C0_0000h, C2_0000h ... FC_0000h and FE_0000h.
* When 512KB RAM is fitted, it appears aliassed at every 512KB block starting at C0_0000h, C8_0000h ... F0_0000h and F8_0000h.
* LOMEM is the 64K of memory already mapped in the host machine.

## Internal CPLD Registers

There are three internal CPLD registers. These are nominally mapped to locations from 0x800000 onwards, but as with the memory only the top two address bits are decoded and the lowest two LSBs are used to select between the registers.

### Address	Register

0x800000	GPIO Direction register (*)
0x800001	GPIO Data register (*)
0x800003	Memory Map/Clock Control register
0x00FE30	Copy of BBC Paged ROM Register

(*) These registers may not be available in all CPLD implementations.

### GPIO

There are 7 GPIO pins available on the L1B, all of which are brought out to the 20W connector. The direction register controls whether individual GPIO pins are inputs (DIR reg bit = 1) or output (DIR reg bit = 0). On startup all GPIOs are programmed as inputs.

NB. Between changing the direction register and reading back new data you need to have a NOP or some other code which doesn't access the data register, to allow one cycle for the contents of the data register to update.


### Memory Map/Clock control Register

Bit	Name	Pin Direction	Reset Val	Function
0	Div4not2	n/a	0	Divide high speed clock by 4 when set, otherwise divide by 2
1	DivEnable	n/a	0	Enable the high speed clock divider
2	ClkInvert	n/a	0	Inverts the high speed clock when set
3	ClkEnable	n/a	0	Enable the high speed clock (default is to use BBC 2Mhz clock)
4	MAP_RAM	n/a	0	When set, switches in fast RAM over the range 0x0000-0x7FFF (*)
5	MAP_ROM	n/a	0	When set, switches in fast RAM in place of the ROM #15 (*)

When compiled without the split memory map feature, only bit 4 is present and is used to select remapping of both RAM and ROM (see below).
On power up the Level 1B board will run locked to the host clock until bit53 in this register is set. Setting this bit allows the CPU to run using the high speed clock for HIMEM accesses.

All these bit have an immediate effect on the high speed clock operation, so some care needs to be taken is programming. The safest way of doing this is to always be executing code from low memory when setting/resetting the bits.

When the MAP_RAM but is set, all accesses by the CPU to the bottom 32KBytes of the LOMEM address range are instead remapped to HIMEM, by just setting address bits A23 and A22. To fit in with most of the BBC video modes the range of addresses from 0x4000-0x7FFF is only shadowed so that all writes to this range go both to the original host RAM and to the the aliassed HIMEM range. This means that writes have to happen at the low speed host clock rate. Reads to this range are made only from the aliassed HIMEM though and can be done at full speed.

The bottom 16K completely replaces the host machines bottom 16K and all reads and writes are at full CPU speed.

When the MAP_ROM bit is set all accesses by the CPU to ROM #15 are instead sent to HIMEM. If this ROM slot is vacant in the BBC, then this can be used as a ROM development area. The main purpose of this mapping though is to accelerate BASIC. By placing the BASIC ROM into slot #15 and then copying its contents into the corresponding HIMEM area (0xFE8000-0xFEBFFFF) before setting the MAP_ROM bit, the system can then run in BASIC at full CPU speed.

Copy of BBC Paged ROM Register

The BBC paged ROM register is located at 0xFE30 in the host memory map. All writes to this location are copied to this CPLD register as well for control of ROM overlays in HIMEM.

RAM Configuration

The RAM socket is intended to take any of the following RAMs and any other pin compatible RAMs and EEPROMs

6116 2Kx8 SRAM (DIP24)
6264 8Kx8 SRAM (DIP28)
62256 32Kx8 SRAM (DIP28)
BS62LV1027 128Kx8 SRAM (DIP32)
BC62LV4007 512Kx8 SRAM (DIP32)
RAMs should be fitted so that the GND pin of the RAM aligns with the bottom of the socket, so for the smaller packages there will be spare socket pins above the VDD pin.

The bank of links is used then to rewire VDD to the correct RAM pin as follows:

  _______ __________________
                    VCC| VCC|  
  ____ _______ ___  A15| A15|    O- 1 --- A17
           VCC|VCC| CE2| A17|----O  2 
  __ _____ /WE|/WE| /WE| /WE|    O- 3 --- VDD
       VCC|CE2|A13| A13| A13|----O  4 
        A8| A8| A8|  A8|  A8|    O- 5 --- A13
        A9| A9| A9|  A9|  A9|
       /WE|A11|A11| A11| A11| (*)
          |   |   |    |    | 
 __6116___|   |   |    |    |
 __8264_______|   |    |    |
 __62256__________|    |    |
 __62LV1027____________|    |
 __62LV4007_________________|

Set the links as follows:

IC	Config	Package	Link Settings
6116	2Kx8	DIL24	3-4
6264	8Kx8	DIL28	2-3 4-5
62256	32Kx8	DIL28	2-3 4-5
BS62LV1027	128Kx8	DIL32	2-3 4-5
BS62LV4007	512Kx8	DIL32	1-2 4-5
The links take care of routing VDD to the correct pin, and all other pins are then connected to the CPLD. Note that the CPLD will need to be programmed correctly for each RAM type. For example the pin marked (*) above need to be /WE on the 2K SRAMs, but is A11 on the larger RAMs. The L1B CPLD programmed for Beeb816 operation can use any of 8K, 128K or 512KB RAMs although only the larger two are expected to be useful.

Serial EEPROM

The board has a single 8 pin socket intended for use with a PCF8581 I2C bus EEPROM, but can also accept a number of other 8 pin I2C parts with some limitations due to pins 1-3 being hard-wired to ground.

I2C devices which can be used are listed below

IC	group- address	sub- address	R/W* bit	Function	Limitations
PCF8570	0b1010	0b000	1/0	256x8 RAM	None
PCF8570C	0b1011	0b000	1/0	256x8 RAM	None
PCF8571	0b1010	0b000	1/0	128x8 RAM	None
PCF8581	0b1010	0b000	1/0	128x8 EEPROM	None
PCF8583	0b1010	0b000	1/0	256x8 RAM and Clock/Calendar	Clock and other timer functions disabled, but RAM accessible.
PCF8594	0b1010	0b00<P> [1]	1/0	512x8 EEPROM	Write-protect function is disabled.
PCF8598	0b1010	0b0<PP> [2]	1/0	1024x8 EEPROM	Write-protect function is disabled. External programming time control unavailable.
[1] Bit <p> is used as the MSB for the internal EEPROM address. [2] The two bit field <pp> is used as the MSBs of the internal EEPROM address

The SDA and SCL lines both have 10k pullup resistors on the board and are connected to pins P13 and P14 of the CPLD respectively. These pins are also available on the 20W IDC Header (see below).

Connector Pinouts

20W IDC Header

          +---------------+------+--------------+
          |  +------------+------+-----------+  |
          |  | 19 17 15 13 11  9  7  5  3  1 |  |
          |  | 20 18 16 14 12 12  8  6  4  2 |  |
          |  +-------------------------------+  |
          +-------------------------------------+
Pin	CPLD Pin	Beeb816 Usage	 	Pin	CPLD Pin	Beeb816 Usage
1	VSS	VSS	 	2	P9 (GCK1)	BBC_CK8
3	P5	PHI2	 	4	P6	n/c
5	P7	n/c	 	6	P11	n/c
7	P13	SDA	 	8	P12(GCK3)	n/c
9	P15	GPIO0	 	10	P14	SCL
11	P17	GPIO1	 	12	P10(GCK2)	n/c
13	P19	GPIO3	 	14	P18	GPIO2
15	P26	n/c	 	16	P20	GPIO4
17	P23	GPIO6	 	18	P22	GPIO5
19	VDD	VDD	 	20	P24	BBC_A14
40W IDC Header (6502 Connector )

  +------------------------------+-----+------------------------------+
  |  +---------------------------+-----+---------------------------+  |
  |  | 39 37 35 33 31 29 27 25 23 21 19 17 15 13 11  9  7  5  3  1 |  |
  |  | 40 38 36 34 32 30 28 26 24 22 20 18 16 14 12 12  8  6  4  2 |  |
  |  +-------------------------------------------------------------+  |
  +-------------------------------------------------------------------+
Skt

Pin

CPLD

Pin

RAM Pin	
CPU

Pin

Beeb816

Usage

2KB	8KB	512KB
1	P74	n/c	n/c	n/c	RSTB	RSTB
3	P5	n/c	n/c	n/c	n/c	PHI2OUT
5	n/c	n/c	n/c	n/c	SOB	n/c
7	P76	n/c	n/c	n/c	n/c	PHI0_IN
9	n/c	n/c	n/c	n/c	n/c	n/c
11	n/c	n/c	n/c	n/c	n/c	n/c
13	P79	n/c	n/c	n/c	n/c	BBC_RNW
15	P33	n/c	n/c	n/c	n/c	BBC_D0
17	P34	n/c	n/c	n/c	n/c	BBC_D1
19	P35	n/c	n/c	n/c	n/c	BBC_D2
21	P36	n/c	n/c	n/c	n/c	BBC_D3
23	P39	n/c	n/c	n/c	n/c	BBC_D4
25	P40	n/c	n/c	n/c	n/c	BBC_D5
27	P43	n/c	n/c	n/c	n/c	BBC_D6
29	P44	n/c	n/c	n/c	n/c	BBC_D7
31	P25	n/c	n/c	n/c	n/c	BBC_A15
33	P24	n/c	n/c	n/c	n/c	BBC_14
35	P53	n/c	n/c	A13	A13	A13
37	P52	n/c	A12	A12	A12	A12
39	VSS	VSS	VSS	VSS	VSS	VSS
2	VSS	VSS	VSS	VSS	VSS	VSS
4	P1	n/c	n/c	n/c	RDY	RDY
6	n/c	n/c	n/c	n/c	n/c	PHI1OUT
8	n/c	n/c	n/c	n/c	IRQB	IRQB
10	n/c	n/c	n/c	n/c	n/c	n/c
12	n/c	n/c	n/c	n/c	NMIB	NMIB
14	P75	n/c	n/c	n/c	n/c	SYNC
16	VDD	VDD	VDD	VDD	VDD	VCC
18	P65	A0	A0	A0	A0	A0
20	P63	A1	A1	A1	A1	A1
22	P61	A2	A2	A2	A2	A2
24	P58	A3	A3	A3	A3	A3
26	P56	A4	A4	A4	A4	A4
28	P55	A5	A5	A5	A5	A5
30	P31	A6	A6	A6	A6	A6
32	P46	A7	A7	A7	A7	A7
34	P47	A8	A8	A8	A8	A8
36	P48	A9	A9	A9	A9	A9
38	P50	A10	A10	A10	A10	A10
40	P51	n/c	A11	A11	A11	A11
Note that the connector pin numbers appear mirrored with respect to a normal R6502 pinout. The IDC connector and DIL header combination undo this mirroring.

JTAG Header

The JTAG header has the same pinout as the MacMall XC9500 Breakout board - see ​here

        +------+
        | 1  2 |
        | 3  4 |
        | 5  6 |
        | 7  - |
        +------+
Pin	JTAG Function
1	VSS
2	VSS
3	TMS
4	TDI
5	TDO
6	TCK
7	VDD

### 3 Pin Molex PCB Connector

```
        +-----------+
        | --------- |
        | 1   2   3 |
        +-----------+
```

Pinout of the 3 pin connector matches the power connector on the MCUMALL breakout board/programmer.

```
Pin	CPLD Pin	Beeb816 Usage
1	VDD	VDD
2	VDD	VDD
3	VSS	VSS

```

### CPLD Pin Out
```
Device : XC95108-10-PC84


   --------------------------------------------------------------  
  /11 10 9  8  7  6  5  4  3  2  1  84 83 82 81 80 79 78 77 76 75 \
 | 12                                                          74 | 
 | 13                                                          73 | 
 | 14                                                          72 | 
 | 15                                                          71 | 
 | 16                                                          70 | 
 | 17                                                          69 | 
 | 18                                                          68 | 
 | 19                                                          67 | 
 | 20                                                          66 | 
 | 21                       XC95108-15-PC84                    65 | 
 | 22                                                          64 | 
 | 23                                                          63 | 
 | 24                                                          62 | 
 | 25                                                          61 | 
 | 26                                                          60 | 
 | 27                                                          59 | 
 | 28                                                          58 | 
 | 29                                                          57 | 
 | 30                                                          56 | 
 | 31                                                          55 | 
 | 32                                                          54 | 
 \ 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 /
   --------------------------------------------------------------  


Pin Signal                         Pin Signal                        
No. Name                           No. Name                          
  1 bbc_adr<15>                      43 cpu_data<1>                   
  2 bbc_data<3>                      44 cpu_data<6>                   
  3 bbc_data<2>                      45 cpu_data<2>                   
  4 bbc_data<1>                      46 ram_ceb                       
  5 bbc_data<0>                      47 cpu_data<3>                   
  6 bbc_sync                         48 cpu_data<4>                   
  7 bbc_rnw                          49 GND                           
  8 GND                              50 cpu_data<5>                   
  9 hsclk                            51 cpu_adr<15>                   
 10 bbc_phi0                         52 cpu_adr<14>                   
 11 bbc_phi1                         53 cpu_adr<13>                   
 12 TIE                              54 cpu_adr<12>                   
 13 bbc_phi2                         55 cpu_adr<11>                   
 14 TIE                              56 cpu_adr<10>                   
 15 TIE                              57 cpu_adr<9>                    
 16 GND                              58 cpu_adr<8>                    
 17 TIE                              59 TDO                           
 18 TIE                              60 GND                           
 19 TIE                              61 cpu_adr<7>                    
 20 gpio<1>                          62 cpu_adr<6>                    
 21 gpio<0>                          63 cpu_adr<5>                    
 22 VCC                              64 VCC                           
 23 ram_adr18                        65 cpu_adr<4>                    
 24 ram_adr17                        66 cpu_adr<3>                    
 25 ram_adr16                        67 cpu_adr<2>                    
 26 ram_web                          68 cpu_adr<1>                    
 27 GND                              69 cpu_adr<0>                    
 28 TDI                              70 bbc_adr<8>                    
 29 TMS                              71 lat_en                        
 30 TCK                              72 bbc_adr<9>                    
 31 TIE                              73 VCC                           
 32 TIE                              74 resetb                        
 33 cpu_vda                          75 bbc_data<7>                   
 34 TIE                              76 bbc_adr<11>                   
 35 cpu_phi2                         77 bbc_data<6>                   
 36 cpu_vpa                          78 VCC                           
 37 TIE                              79 bbc_data<5>                   
 38 VCC                              80 bbc_adr<14>                   
 39 cpu_rnw                          81 bbc_data<4>                   
 40 cpu_data<7>                      82 bbc_adr<12>                   
 41 cpu_data<0>                      83 bbc_adr<10>                   
 42 GND                              84 bbc_adr<13>                   


Legend :  NC  = Not Connected, unbonded pin
         PGND = Unused I/O configured as additional Ground pin
         TIE  = Unused I/O floating -- must tie to VCC, GND or other signal
         VCC  = Dedicated Power Pin
         GND  = Dedicated Ground Pin
         TDI  = Test Data In, JTAG pin
         TDO  = Test Data Out, JTAG pin
         TCK  = Test Clock, JTAG pin
         TMS  = Test Mode Select, JTAG pin
  PROHIBITED  = User reserved pin
```