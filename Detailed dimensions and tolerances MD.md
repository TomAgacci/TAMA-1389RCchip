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
