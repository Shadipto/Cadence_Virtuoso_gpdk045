<!-- README for the Cadence Virtuoso gpdk045 design library -->
 
<!-- Banner -->
```text
 +==================================================================+
 |                                                                  |
 |     C M O S   V L S I   D E S I G N   L I B R A R Y              |
 |     Cadence Virtuoso  |  gpdk045 (45 nm)  |  Full Custom         |
 |                                                                  |
 +==================================================================+
 
          VDD ----+-------------------+---- VDD
                  |                   |
                |-+ PMOS              |
         IN ---o|                     |     Schematic -> Symbol
                |-+                   |          |
                  +------- OUT        |          v
                |-+                   |     Simulation -> Layout
         IN ----|                     |                     |
                |-+ NMOS              |                     v
                  |                   |                DRC -> LVS
          GND ----+-------------------+---- GND
```
 
**Transistor-level digital circuits, designed by hand in 45 nm CMOS,
from single inverters to a hierarchical 4:1 multiplexer.**
 
<!-- Headline numbers, taken from the reports in this repo -->
```text
 +----------------+----------------+----------------+----------------+
 |       18       |       16       |     16 / 16    |     16 / 16    |
 |    circuits    |    layouts     |   DRC clean    |   LVS match    |
 +----------------+----------------+----------------+----------------+
```
 
## Design Flow
 
<!-- Steps followed for each cell -->
```text
 [1] Schematic --> [2] Symbol --> [3] Testbench --> [4] ADE simulation
                                                            |
     [7] LVS <------ [6] DRC <------ [5] Layout <-----------+
     (Pegasus)       (Pegasus)       (Layout Suite)
```
 
## Cell Catalog
 
`MOS` = transistor count. `'` = NOT, `.` = AND, `+` = OR, `^` = XOR.
 
### Basic Gates
 
```text
+-----------------+------------+-----+--------+-----+-------+
| Cell            | Function   | MOS | Layout | DRC | LVS   |
+-----------------+------------+-----+--------+-----+-------+
| cmos_NOT_dipto  | Y = A'     | 2   | yes    | 0   | MATCH |
| cmos_NAND_dipto | Y = (A.B)' | 4   | yes    | 0   | MATCH |
| cmos_NOR_dipto  | Y = (A+B)' | 4   | yes    | 0   | MATCH |
| cmos_AND_dipto  | Y = A.B    | 6   | yes    | 0   | MATCH |
| cmos_OR_dipto   | Y = A+B    | 6   | yes    | 0   | MATCH |
| cmos_XOR_dipto  | Y = A^B    | 12  | yes    | 0   | MATCH |
+-----------------+------------+-----+--------+-----+-------+
```
 
### Complex Gates
 
```text
+------------------------+---------------------+-----+--------+-----+-------+
| Cell                   | Function            | MOS | Layout | DRC | LVS   |
+------------------------+---------------------+-----+--------+-----+-------+
| cmos_AOI21_dipto       | Y = (A.B + C)'      | 6   | yes    | 0   | MATCH |
| cmos_OAI31_dipto       | Y = ((A+B+C).D)'    | 8   | yes    | 0   | MATCH |
| cmos_project_final     | F = ((A+B).(C+D))'  | 8   | yes    | 0   | MATCH |
| cmos_OEL_Final         | Y = ((A+B').C + D)' | 10  | yes    | 0   | MATCH |
| cmos_AND_OR_using_NAND | Y = A.B + C'        | 8   | yes    | 0   | MATCH |
+------------------------+---------------------+-----+--------+-----+-------+
```
 
### Multiplexers
 
```text
+-------------------+----------------------------+-----+--------+-----+-------+
| Cell              | Function                   | MOS | Layout | DRC | LVS   |
+-------------------+----------------------------+-----+--------+-----+-------+
| cmos_2x1MUX_dipto | Y = S'.D0 + S.D1           | 12  | yes    | 0   | MATCH |
| cmos_4x1MUX_dipto | 3 x 2:1 MUX (hierarchical) | 36  | yes    | 0   | MATCH |
+-------------------+----------------------------+-----+--------+-----+-------+
```
 
### Inverter Variants
 
```text
+-----------------------------+----------------------------+-----+--------+-----+-------+
| Cell                        | Function                   | MOS | Layout | DRC | LVS   |
+-----------------------------+----------------------------+-----+--------+-----+-------+
| cmos_inverter_dipto_LAB2    | Inverter, Wp/Wn = 2u/1u    | 2   | yes    | 0   | MATCH |
| cmos_trisate_inverter_dipto | Y = IN' if EN=1, else Hi-Z | 6   | yes    | 0   | MATCH |
| cmos_dynamic_inverter_dipto | Precharge / evaluate (EN)  | 3   | yes    | 0   | MATCH |
+-----------------------------+----------------------------+-----+--------+-----+-------+
```
 
### Sequential Circuits (schematic + simulation)
 
```text
+------------------------+-------------+-----+--------+-----+-----+
| Cell                   | Function    | MOS | Layout | DRC | LVS |
+------------------------+-------------+-----+--------+-----+-----+
| cmos_SR_Latch_dipto    | SR latch    | -   | -      | -   | -   |
| cmos_D_Flip_Flop_dipto | D flip-flop | -   | -      | -   | -   |
+------------------------+-------------+-----+--------+-----+-----+
```
 
## Spotlight: Hierarchical 4:1 MUX
 
<!-- Built by reusing the verified 2:1 MUX cell three times -->
```text
            +---------+
   D0 ------|         |
            | 2:1 MUX |------+
   D1 ------|   XI0   |      |      +---------+
            +----+----+      +------|         |
                 S0                 | 2:1 MUX |------ Y
            +----+----+      +------|   XI2   |
   D2 ------|         |      |      +----+----+
            | 2:1 MUX |------+           S1
   D3 ------|   XI1   |
            +----+----+
                 S0
```
 
## Repository Layout
 
<!-- Every circuit follows the same folder pattern -->
```text
Cadence_Virtuoso_gpdk045/        <- the Virtuoso library
|
+-- <cell>/
|   +-- schematic/               <- transistor-level circuit
|   +-- symbol/                  <- symbol for hierarchical reuse
|   +-- layout/                  <- physical design
|   +-- verification/
|       +-- DRC/                 <- design rule check reports (*.sum)
|       +-- LVS/                 <- layout vs. schematic (*.rep, *.cdl)
|
+-- <cell>_tb/
|   +-- schematic/               <- testbench
|   +-- simulation/ (or similar) <- ADE (maestro) setup and history
|
+-- NOT/, NOT_TB/                <- extra inverter schematic practice
+-- cdsinfo.tag
+-- LICENSE
```
 
## Getting Started
 
**Requirements:** Cadence Virtuoso, a simulator in ADE (e.g. Spectre),
Pegasus for DRC/LVS, and the Cadence `gpdk045` PDK (not included here).
 
```bash
# 1. Clone the library
git clone https://github.com/Shadipto/Cadence_Virtuoso_gpdk045.git
 
# 2. Register it in the cds.lib of your Virtuoso working directory
#    (use your own absolute path; gpdk045 must already be defined there)
echo "DEFINE Cadence_Virtuoso_gpdk045 /path/to/Cadence_Virtuoso_gpdk045" >> cds.lib
 
# 3. Launch Virtuoso, then open any cell from Library Manager
virtuoso &
```
 
**Devices used:** `g45n1svt` (NMOS) and `g45p1svt` (PMOS), L = 45 nm.
 
## Author
 
```text
 +-------------------------------------------------------------+
 |  Shadipto Pranto (Dipto)                                    |
 |  CSE Undergraduate, AIUB, Dhaka, Bangladesh                 |
 |  Interests: VLSI, FPGA accelerators, deep learning hardware |
 +-------------------------------------------------------------+
```
 
[Portfolio](https://shadipto.vercel.app) |
[GitHub](https://github.com/Shadipto) |
[LinkedIn](https://linkedin.com/in/shadipto-pranto-a10427354)
 
## License
 
Released under the [MIT License](LICENSE).
The gpdk045 PDK belongs to Cadence and is not covered by this license.
 
