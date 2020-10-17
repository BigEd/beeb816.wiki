## Internal CPLD Register

Beeb816 has one dedicated internal register which is nominally mapped to 0x800000, but decoded lazily to match only the top two bits of the bank address.

| Bit	| Name	| Reset Val | Function |
|-------|-------|-----------|----------|
| 0	| Clock Divider Low   | 0 | Divider bits select divide by 1 (00), 2(01), 4(10 or 11)|
| 1	| Clock Divider High | 0 |  |
| 2	| EnableHSClk  | 0 | when set, enables high speed clock operation |
| 3	| 0    | 0 | unused |
| 4	| MAP_ROM      | 0 | Remaps ROM 4-7, 12-15 accesses to fast RAM|
| 5	| MAP_MOS    |  0 | Remaps MOS ROM to fast RAM |
| 6     | 0         | 0 | unused |
| 7     | Shadow RAM | 0 | Select between Shadow RAM and cached VRAM from 0x3000-0x7FFF |

## Copy of BBC Paged ROM Register

The BBC paged ROM register is located at 0xFE30 in the host memory map. All writes to this location are copied to a register in the CPLD as well for control of ROM overlays in HIMEM.

# Out-of-Date Beeb816 Mk1 Info below this point


## Beeb816 Memory Map

In Beeb816 mode the board can take either a 128KByte or a 512KByte SRAM. The memory map of the resulting system is as follows

```          
              ______________________
   FF_FFFFh  |   HIMEM RAM          |
             :                      :
             :                      :
   C0_0000h  |______________________|  Memory accesses in this area may run at
   Bx_FFFFh  |   HIMEM IO Space     |  higher speed.
             :                      :
             :                      :
   8x_0000h  |______________________|  ______________
   0F_FFFFh  |                      | 
             :   unused             :
   01_0000h  :                      :
             |______________________|  
   00_FFFFh  |                      |  
             :   Host (6502)        :  Lomem
             :   memory space       :
   00_0000h  |______________________|

```

The memory map keeps the address decoding simple to reduce the CPLD resources required and to run at speed in native 65816 mode.

* all HIMEM (LOMEM) accesses are detected by ADDR<23> being set (reset)
* HIMEM IO accesses are detected by ADDR<23:22> = 0b10
* HIMEM memory accesses are detected by ADDR<23:22>= 0b11
* When 128KB RAM is fitted, it appears aliassed at every 128KB block starting at C0_0000h, C2_0000h ... FC_0000h and FE_0000h.
* When 512KB RAM is fitted, it appears aliassed at every 512KB block starting at C0_0000h, C8_0000h ... F0_0000h and F8_0000h.
* LOMEM is the 64K of memory already mapped in the host machine.

## Internal CPLD Registers

There are three internal CPLD registers. These are nominally mapped to locations from 0x800000 onwards, but as with the memory only the top two address bits are decoded and the lowest two LSBs are used to select between the registers.

| Address |	Register |
|---------|--------------|
| 0x800000 |	GPIO Direction register (*) |
| 0x800001 |	GPIO Data register (*) |
| 0x800003 |	Memory Map/Clock Control register |
| 0x00FE30 |	Copy of BBC Paged ROM Register |

(*) These registers may not be available in all CPLD implementations.

### GPIO

There are 6 GPIO pins available on the board, all of which are brought out to the 10W connector. The direction register controls whether individual GPIO pins are inputs (DIR reg bit = 0) or output (DIR reg bit = 1). On startup all GPIOs are programmed as inputs.

### Memory Map/Clock control Register

| Bit	| Name	| Reset Val | Function |
|-------|-------|-----------|----------|
| 0	| Divider Lo   | 0 | Divider bits select divide by 1 (00), 2(01), 4(10) or 8(11)|
| 1	| Divider High | 0 |  |
| 2	| 0    | 0 | unused |
| 3	| 0    | 0 | unused |
| 4	| MAP_RAM      | 0 | When set, switches in fast RAM over the range 0x2000-0x7FFF (*) |
| 5	| MAP_ROM      | 0 | When set, switches in fast RAM in place of ROM #15 (*) |
| 6     | EnableHSClk  | 0 | when set, enables high speed clock operation |
| 7     | 0         | 0 | unused |


On power up the board will run locked to the host clock until bit6 in this register is set. 

All these bit have an immediate effect on the high speed clock operation, so some care needs to be taken is programming. The safest way of doing this is to always be executing code from low memory when setting/resetting the bits.

When the MAP_RAM but is set, all accesses by the CPU to the bottom 32KBytes of the LOMEM address range are instead remapped to HIMEM, by just setting address bits A23 and A22. To fit in with most of the BBC video modes the range of addresses from 0x2000-0x7FFF is only shadowed so that all writes to this range go both to the original host RAM and to the the aliassed HIMEM range. Writes have to happen at the low speed host clock rate but reads in this range are made only from the aliassed HIMEM and can be done at full speed.

The bottom 8K completely replaces the host machines bottom 16K and all reads and writes are at full CPU speed.

When the MAP_ROM bit is set all accesses by the CPU to ROM #15 are instead sent to HIMEM. If this ROM slot is vacant in the BBC, then this can be used as a ROM development area. The main purpose of this mapping is to accelerate BASIC. By placing the BASIC ROM into slot #15 and then copying its contents into the corresponding HIMEM area (0xFE8000-0xFEBFFFF) before setting the MAP_ROM bit, the system can then run in BASIC at full CPU speed.

## Copy of BBC Paged ROM Register

The BBC paged ROM register is located at 0xFE30 in the host memory map. All writes to this location are copied to this CPLD register as well for control of ROM overlays in HIMEM.

## Connector Pinouts

### 40W IDC Header (6502 Connector )

```
  +------------------------------+-----+------------------------------+
  |  +---------------------------+-----+---------------------------+  |
  |  | 39 37 35 33 31 29 27 25 23 21 19 17 15 13 11  9  7  5  3  1 |  |
  |  | 40 38 36 34 32 30 28 26 24 22 20 18 16 14 12 12  8  6  4  2 |  |
  |  +-------------------------------------------------------------+  |
  +-------------------------------------------------------------------+
```

| Skt Pin | Beeb816   |
|------|--------------|
| 1    | RSTB      |
| 3    | PHI2OUT   |
| 5    | n/c       |
| 7    | PHI0_IN   |
| 9    | n/c       |
| 11   | n/c       |
| 13   | BBC_RNW   |
| 15   | BBC_D0    |
| 17   | BBC_D1    |
| 19   | BBC_D2    |
| 21   | BBC_D3    |
| 23   | BBC_D4    |
| 25   | BBC_D5    |
| 27   | BBC_D6    |
| 29   | BBC_D7    |
| 31   | BBC_A15   |
| 33   | BBC_14    |
| 35   | A13       |
| 37   | A12       |
| 39   | VSS       |
| 2    | VSS       |
| 4    | RDY       |
| 6    | PHI1OUT   |
| 8    | IRQB      |
| 10   | n/c       |
| 12   | NMIB      |
| 14   | SYNC      |
| 16   | VCC       |
| 18   | A0        |
| 20   | A1        |
| 22   | A2        |
| 24   | A3        |
| 26   | A4        |
| 28   | A5        |
| 30   | A6        |
| 32   | A7        |
| 34   | A8        |
| 36   | A9        |
| 38   | A10       |
| 40   | A11       |


Note that the connector pin numbers appear mirrored with respect to a normal R6502 pinout. The IDC connector and DIL header combination undo this mirroring.

### JTAG Header

The JTAG header has the same pinout as the MacMall XC9500 Breakout board:

```
        +------+
        | 1  2 |
        | 3  4 |
        | 5  6 |
        | 7  - |
        +------+
```
| Pin |	JTAG Function |
|-----|---------------|
|1 |	VSS |
|2 |	VSS |
|3 |	TMS |
|4 |	TDI |
|5 |	TDO |
|6 |	TCK |
|7 |	VDD |

### 3 Pin Molex PCB Connector

```
        +-----------+
        | --------- |
        | 1   2   3 |
        +-----------+
```

Pinout of the 3 pin connector matches the power connector on the MCUMALL breakout board/programmer.

| Pin	| CPLD Pin	| Beeb816 Usage |
|-------|-------|-----|
| 1	| VDD	| VDD |
| 2	| VDD	| VDD |
| 3	| VSS	| VSS |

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