## Bill Of Materials
 
The following table is an example BOM from Digi-Key. 

| Manufacturer Part Number | Manufacturer                    | Digi-Key Part Number | Customer Reference            | Reference Designator | Quantity | Unit Price | Extended Price | Description                      |
|--------------------------|---------------------------------|----------------------|-------------------------------|----------------------|----------|------------|----------------|----------------------------------|
| AS6C4008-55PCN           | Alliance Memory, Inc.           | 1450-1027-ND         | 512Kx8 SRAM                   | SRAM                 | 1        | 3.71000    | £3.71          | IC SRAM 4M PARALLEL 32DIP        |
| A 32-LC-TT               | Assmann WSW Components          | AE10354-ND           | 32pin DIL Socket              | SRAM (Socket)        | 1        | 0.36000    | £0.36          | CONN IC DIP SOCKET 32POS TIN     |
| A 20-LC-TT               | Assmann WSW Components          | AE9998-ND            | 20 pin DIL socket             | IC2 (Socket)         | 1        | 0.22000    | £0.22          | CONN IC DIP SOCKET 20POS TIN     |
| EEA-GA1E220H             | Panasonic Electronic Components | P15803CT-ND          | 22uF Electrolytic Cap         | C22U_0               | 1        | 0.20000    | £0.20          | CAP ALUM 22UF 20% 25V RADIAL     |
| PRPC040SAAN-RC           | Sullins Connector Solutions     | S1011EC-40-ND        | Pin strip for JTAG/GPIO pins  | JTAG, GPIO           | 1        | 0.51000    | £0.51          | CONN HEADER VERT 40POS 2.54MM    |
| 0022272031               | Molex                           | WM4112-ND            | 3 Pin molex for power         | PWR                  | 1        | 0.29000    | £0.29          | CONN HEADER VERT 3POS 2.54MM     |
| A-CCS 084-Z-T            | Assmann WSW Components          | AE11110-ND           | PLCC84 Socket                 | CPLD (Socket)        | 1        | 1.21000    | £1.21          | IC PLCC SOCKET 84POS TIN         |
| A 40-LC-TT               | Assmann WSW Components          | AE10008-ND           | 40 pin DIP Socket for CPU     | CPU (Socket)         | 1        | 0.39000    | £0.39          | CONN IC DIP SOCKET 40POS TIN     |
| XG4A-4034                | Omron Electronics Inc-EMC Div   | OR893-ND             | 40 pin PCB header (latching)  | CON                  | 1        | 1.94000    | £1.94          | CONN HEADER R/A 40POS 2.54MM     |
| ADIP 40Z-LC              | Assmann WSW Components          | HDP40S-ND            | 40 Pin DIL Header             | None                 | 1        | 1.57000    | £1.57          | CONN DIP HDR IDC 40POS VERT      |
| 1658621-9                | TE Connectivity AMP Connectors  | AKC40H-ND            | 40 Pin IDC Female Connector   | None                 | 1        | 1.55000    | £1.55          | CONN RCPT 40P IDC 26-28AWG GOLD  |
| SN74LS373N               | Texas Instruments               | 296-1660-5-ND        | SN73LS373 Octal Address Latch | IC2                  | 1        | 0.72000    | £0.72          | IC OCT D-TYPE LATCH 20-DIP       |
| 3365/40 300              | 3M                              | 3M157807-1-ND        | Ribbon Cable                  | None                 | 1        | 1.48000    | £1.48          | CBL RIBN 40COND 0.050 GRAY 1'    |
| R82DC3100CK50K           | KEMET                           | 399-19779-1-ND       | Decoupling Caps               | C100N_1 .. C100N_6   | 6        | 0.20000    | £1.20          | CAP FILM 0.1UF 10% 63VDC RAD     |
| ACO-50.000MHZ-EK         | Abracon LLC                     | 535-9219-5-ND        | TTL Oscillator                | OSC                  | 1        | 1.51000    | £1.51          | XTAL OSC XO 50.0000MHZ HCMOS TTL |
| 1107741                  | Aries Electronics               | A462-ND              | Oscillator Socket             | OSC (Socket)         | 1        | 0.58000    | £0.58          | OSCILLATOR SOCKET FULL SIZE 4PIN |


Additionally you will need to source the following parts

* WDC 65C816 CPU in a 40 Pin DIL package
* Xilinx XC95108 CPLD in a PLCC84 package
* Beeb816 Mk2 PCB 

Optionally there are pads for 2 0.1uF 0402 SMD capacitors on the bottom of the PCB, behind the CPLD. These will improve the CPLD decoupling further, but the three adjacent 0.1uF through-hole capacitors have been found to be adequate during board testing.

## PCB Layout

![Board Component Side](https://github.com/biged/beeb816/blob/master/doc/Beeb816_mk2_Components.png )

