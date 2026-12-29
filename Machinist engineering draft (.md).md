Copyright © 2026 Maximillian C Smith
License: CC BY-NC-ND 4.0 International

# TAMA-1389RC machining and engineering draft v0.2
Work order TAMA-1389RC-MFG-002. Engineering RFQ / prototype review only; NOT RELEASED FOR FABRICATION.

## 1. Scope
Independent MT1389DE-class media SoC; not a pin-compatible replacement. Preserve original 52-transistor PM1 node map, ROM and NRME. Compact architecture uses time-shared arithmetic. Original 1056 cells/54912 MOSFETs reduced to 416/21632, saving 33280 arithmetic MOSFETs (60.606%). Extra mux/control/register overhead excluded. Real-time decoding not verified.

## 2. Reciprocal reduction
For x,y>0, principal complex roots yield left side sqrt(x/y), right side sqrt(y/x); the two are reciprocals, not generally equal. Compute via operand reversal or reciprocal, with precision and zero guards. ROM IDs 50-57 for reciprocal ratio, inverse ratio, root ratio, inverse root ratio, reversal, shared array selection, reuse, scheduler. The transistor count reduction is from hardware time sharing, not a mathematical proof of smaller silicon.

## 3. Logical arithmetic allocation
| Block | Lanes | Bits/lane | PM1 | MOSFETs |
|---|---:|---:|---:|---:|
| Control ALU | 1 | 32 | 32 | 1664 |
| Address/DMA | 1 | 32 | 32 | 1664 |
| Video transform | 4 | 32 | 128 | 6656 |
| Motion reconstruction | 4 | 16 | 64 | 3328 |
| Color/filter | 4 | 16 | 64 | 3328 |
| Audio DSP | 2 | 32 | 64 | 3328 |
| Servo arithmetic | 1 | 32 | 32 | 1664 |
| Total | 17 | | 416 | 21632 |

## 4. Size ratios and drafting dimensions
Reference assumed area per PM1 = 100 um² (not PDK-extracted). Arithmetic-only area compact = 41600 um² = 0.0416 mm² = 41600000000 nm²; original = 105600 um² = 0.1056 mm². Area ratio compact/original = 13/33 = 0.393939; equivalent square side ratio = sqrt(13/33) = 0.627646. Square-equivalent sides approximately 203.961 um and 324.962 um respectively. The arithmetic area is not the die footprint or a machining pocket size.

Illustrative logical floorplan grid: 26 columns x 16 rows = 416 cells; assumed square pitch 10 um yields 260 x 160 um arithmetic-only envelope. This is a planning rectangle, not device geometry or an actual place-and-route result. Logical cell index i: column i mod 26, row floor(i/26), nominal coordinate (10*column,10*row) um. Actual pitch, routing, guard rings, memory and pad ring TBD after PDK layout. Candidate SKY130 130 nm process designation is not a transistor pitch or die thickness.

| Dimension | mm | um | nm |
|---|---:|---:|---:|
| Card length | 85.60 | 85600 | 85600000 |
| Card width | 53.98 | 53980 | 53980000 |
| Card thickness maximum target | 0.760 | 760 | 760000 |
| Assumed arithmetic grid X | 0.260 | 260 | 260000 |
| Assumed arithmetic grid Y | 0.160 | 160 | 160000 |

Card outline is a stretch target carried from Nano64; multimedia connectors, SDRAM and cooling may require larger assembly. Mechanical CAD dimensions shall be based on approved package drawing, not grid dimensions.

## 5. Power-to-size scale
Reference model from previous TAMA design: 3.75 uW per PM1 at 1.8 V and 1 MHz; constant activity assumption. P=3.75*N*(f/1MHz)*(V/1.8)^2 uW; I=P/V; A=100*N um². Compact arithmetic power density at 1 MHz is 37.5 nW/um² or 3.75 W/cm²; at 100 MHz extrapolation is 375 W/cm² over assumed arithmetic area, not package heat flux. These high model densities signal the need to characterize actual switching/load and thermal spreading; do not use as design limits. Power ratio 13/33 at equal frequency and activity; no guaranteed total MCU/SoC power reduction. Energy/op=P/throughput, throughput from measured scheduler; no assumed real-time equivalence.

| Clock | Power (mW) | Current (mA) |
|---:|---:|---:|
| 0.125 MHz | 0.19500 | 0.1083 |
| 1 MHz | 1.56 | 0.8667 |
| 4 MHz | 6.24 | 3.4667 |
| 27 MHz | 42.12 | 23.4000 |
| 100 MHz | 156.00 | 86.6667 |
Inverse sizing: subtract memory, PHY, leakage and other reservations from total budget before N_max=floor(P_arithmetic_uW/[3.75*(f/1MHz)*(V/1.8)^2]). Round down to complete lanes. Use thermal resistance and measured total power to estimate temperature rise. Pico/nano/micro factors 1e-12/1e-9/1e-6; 1 um=1000 nm=1000000 pm. A_nm²=A_um²*1000000. No universal conversion between watts and length.

## 6. Mechanical stack budget (not approved)
| Layer | um | mm | fraction of 760 um |
|---|---:|---:|---:|
| Top cover | 100 | .100 | 13.16% |
| Bottom cover | 100 | .100 | 13.16% |
| Carrier | 100 | .100 | 13.16% |
| Die + interconnect envelope | 200 | .200 | 26.32% |
| Adhesive/encapsulation | 100 | .100 | 13.16% |
| Integration/tolerance reserve | 160 | .160 | 21.05% |
| Total | 760 | .760 | 100% |
Do not add overlapping layers twice. Final worst-case stack, thermal spreader, memory and connector heights require approval. Maximum 0.760 mm at all inspection points only if card form factor retained.

## 7. Machinist operations
Datum A lower surface, B long edge, C adjacent short edge; origin B/C intersection projected onto A. X length, Y width, Z thickness. OP010 receive and record material; OP020 supported fixture and align; OP030 cut approved perimeter; OP040 pocket machining HOLD until actual package drawing; OP050 routing clearance and alignment; OP060 clean/deburr and ESD controls; OP070 inspect dimensions; OP080 qualified die attachment/interconnect; OP090 encapsulation; OP100 final thickness, electrical continuity, insulation and thermal inspection. Pocket X/Y/Z, corner radius, finish, flatness, feeds, speeds, tool diameter and material TBD. No machining active silicon with conventional CNC. Use calibrated low-force thickness gauge and optical metrology; record serial/lot and deviations.

## 8. Foundry process and verification
Select approved PDK and qualified IP; create PM1 schematic/layout with W/L from SPICE; characterize PVT and extract actual area; implement RTL scheduler, video parser, IDCT, audio, DMA, servo, memory and analog interfaces; synthesize and route; DRC/LVS/ERC/STA, extraction, antenna, IR drop, electromigration and thermal checks. Verify all PM1 states, carry chains, scheduler conflicts, MPEG-2 real-time frame deadlines, reference PCM/frame matching and SDRAM bandwidth. Reduced video lanes are 4 vs 16 (4x serialized workload if unchanged); other shared blocks may need 2x scheduling capacity. FPGA prototype before tapeout. Foundry GDS/OASIS, package drawing and test reports mandatory. Qualified facility handles die thinning and assembly. Optical front end and safety interlocks are separate. Approved STEP/DXF and inspection plan mandatory before machining production. Signoffs: electrical, mechanical, foundry, assembly, QA.

Sources: https://skywater-pdk.readthedocs.io/en/main/rules.html ; https://www.datasheetcafe.com/mt1389de-datasheet-pdf/ .
