Copyright © 2026 Maximillian C Smith
License: CC BY-NC-ND 4.0 International

# TAMA-1389RC machining and engineering draft v0.3
Work order TAMA-1389RC-MFG-002. See DIMENSIONS_AND_TOLERANCES.md for the controlling proposed coupon and worst-case stack schedule; it supersedes the earlier nominal stack allocation. Engineering RFQ / prototype review only; NOT RELEASED FOR FABRICATION.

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


---

Copyright © 2026 Maximillian C Smith
License: CC BY-NC-ND 4.0 International

# Detailed dimension and tolerance schedule — TAMA-1389RC v0.3
Engineering quotation / coupon trial only. All numerical tolerances below are proposed internal targets, not ISO compliance claims, foundry rules, or released production specifications. Units mm unless explicitly indicated. Datum A bottom major surface; B long edge; C adjacent short edge. Measure in free state on supported fixture without deforming laminate. Actual material, die and package drawings remain mandatory.

## 1. Card outline and mechanical coupon
| ID | Feature | Nominal mm | Lower mm | Upper mm | Proposed inspection |
|---|---|---:|---:|---:|---|
| M01 | Length X | 85.600 | 85.500 | 85.700 | Optical CMM |
| M02 | Width Y | 53.980 | 53.880 | 54.080 | Optical CMM |
| M03 | Finished thickness Z | 0.720 | 0.680 | 0.760 | Low-force gauge |
| M04 | Corner radius | 3.180 | 3.080 | 3.280 | Optical comparator |
| M05 | Free-state flatness | — | 0 | 0.150 | Noncontact surface scan |
| M06 | Adjacent edge perpendicularity | — | 0 | 0.100 | Optical CMM relative B |
| M07 | Edge burr height | — | 0 | 0.020 | Optical profilometer |
| M08 | Coupon pocket floor flatness | — | 0 | 0.020 | Optical profilometer |
| M09 | Coupon bonding surface Ra | — | — | 1.6 µm | Profilometer; adhesive supplier approval |

M03 nominal changed from maximum-envelope allocation to 0.720 mm nominal to allow a positive tolerance. Lower limit is provisional, subject to structural tests. Corner radius is candidate only; verify selected card standard if compliance is required. Flatness, perpendicularity and pocket finish are trial targets, not proven achievable for a thin flexible carrier.

## 2. Worst-case non-overlapping thickness budget
| Layer | Nominal µm | Minus µm | Plus µm | Minimum µm | Maximum µm |
|---|---:|---:|---:|---:|---:|
| Top cover | 100 | 5 | 5 | 95 | 105 |
| Bottom cover | 100 | 5 | 5 | 95 | 105 |
| Carrier | 100 | 5 | 5 | 95 | 105 |
| Die, attach and interconnect envelope | 200 | 10 | 10 | 190 | 210 |
| Adhesive / encapsulation not counted above | 100 | 5 | 5 | 95 | 105 |
| Other integration layers | 120 | 10 | 10 | 110 | 130 |
| Total | 720 | 40 | 40 | 680 | 760 |

Worst-case sum, not RSS. Each budget is a Z envelope rather than a supplier capability statement. Avoid double-counting adhesive/interconnect already included elsewhere. Earlier 760 µm allocation is superseded by this 720 µm nominal / 760 µm maximum schedule. Die envelope does not imply bare die thickness. If actual layers cannot meet the budget, redesign the carrier rather than thinning the die without supplier approval.

## 3. Logical semiconductor dimension ratios
| Feature | Nominal µm | Nominal nm | Tolerance / status |
|---|---:|---:|---|
| Candidate process designation | 0.130 | 130 | Label only; not a dimensional tolerance |
| Assumed PM1 cell pitch X/Y | 10 | 10000 | Model only; actual PDK layout TBD |
| Arithmetic grid X, 26 cells | 260 | 260000 | Model only |
| Arithmetic grid Y, 16 cells | 160 | 160000 | Model only |
| Compact square-equivalent side | 203.961 | 203961 | Computed from modeled area |
| Original square-equivalent side | 324.962 | 324962 | Computed from modeled area |
| Arithmetic grid area | 41600 µm² | 41600000000 nm² | Model only |

416 PM1 modules × 52 MOSFETs = 21632 arithmetic MOSFETs. Area ratio 13/33; equivalent linear ratio sqrt(13/33) approximately 0.627646. The grid excludes routing overhead, memory, analog, pads and thermal structures. No CNC pocket or mask dimensions may be inferred from it.

## 4. Pocket and fixture dimension schedule
Use approved supplier maximum package envelope Lmax, Wmax, Hmax and minimum carrier structural floor t_floor. All computed pocket dimensions must satisfy worst-case stack, adhesive and keep-out requirements. The example below is for a nonfunctional dummy coupon only, not a chip package specification.
| Feature | Rule / coupon nominal | Proposed coupon tolerance | Release condition |
|---|---|---|---|
| Pocket X | Lmax + 2c; coupon 2.100 mm | ±0.020 mm | Package outline and assembly clearance approved |
| Pocket Y | Wmax + 2c; coupon 2.100 mm | ±0.020 mm | Same |
| Side clearance c | Coupon 0.050 mm per side for 2.000 mm maximum dummy | Minimum 0.040 mm if centered | Position and assembly error budget separate |
| Pocket center X | Coupon 42.800 mm from C | ±0.025 mm | Actual component location TBD |
| Pocket center Y | Coupon 26.990 mm from B | ±0.025 mm | Actual component location TBD |
| Pocket depth | Coupon 0.050 mm | ±0.010 mm | Verify remaining floor; no active die installed |
| Residual floor | Coupon minimum 0.035 mm on 0.095 mm minimum carrier | Minimum only | Structural qualification required |
| Pocket internal radius | Coupon 0.100 mm | ±0.020 mm | Dummy corner shape and tool clearance approved |
| Routing clearance | TBD by package and interconnect | TBD | Electrical/layout review |

Minimum centered side clearance = (2.080−2.000)/2 = 0.040 mm. Actual placement error reduces clearance; qualify separately. Coupon pocket depth is not intended to accommodate the 200 µm assembly envelope. Do not machine a functional carrier using coupon numbers. The 100 µm carrier cannot support a 200 µm deep blind pocket; use independently approved multilayer/open-cavity construction if needed.

## 5. Foundry dimensions requiring PDK-specific limits
| Parameter | Nominal | Min/max / tolerance source | Verification |
|---|---|---|---|
| PMOS/NMOS channel L and W | TBD | Approved PDK and characterized device sizing | SPICE + LVS |
| Gate/contact/via spacing and enclosure | TBD | Exact process/layer rule deck | DRC |
| Metal width, spacing, thickness | TBD | Rule deck and current-density limits | DRC + EM/IR |
| PM1 physical cell boundary | TBD | Extracted layout | LEF/GDS/LVS |
| Die X/Y; seal ring and scribe allowance | TBD | Foundry die/package drawing | Foundry review |
| Bare die and attach thickness | TBD | Qualified thinning/assembly supplier | Supplier metrology |
| Pad pitch and bond/flip-chip geometry | TBD | Qualified pad and packaging rules | Assembly inspection |

## 6. Inspection and acceptance
Record nominal, lower/upper limit, measured value, instrument ID, calibration date, uncertainty, lot and pass/hold. Proposed gauge resolution ≤ 0.005 mm for finished thickness and ≤ 0.002 mm for coupon depth; resolution is not measurement uncertainty. Use a documented guard-band decision rule: accept upper-limited features only when measured value plus expanded uncertainty is within limit; analogous lower-limit check. Measure finished thickness at nine points (three by three distributed over usable flat area, plus local component high points); avoid unsupported compression. Check outline and corners optically, flatness in free state, inspect bonding and delamination. Hold any ambiguous or out-of-limit result for engineering disposition. No production release until material, package, thermal and physical design qualification complete.
