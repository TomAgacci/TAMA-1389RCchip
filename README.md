# TAMA-1389RCchip
A MediaTek MT1389DE equivalent chip and manufacturing documentation

Recommended verification sequence
Test the PlusMinus arithmetic cells.
Compile and simulate the complete processor RTL.
Test MPEG-2 decoding against reference video frames.
Verify audio and video synchronization.
Verify 720 × 480 interlaced video timing.
Test memory bandwidth and sustained playback.
Synthesize the complete design for FPGA operation.
Verify power consumption and timing.

Copyright © 2026 Maximillian C Smith
License: CC BY-NC-ND 4.0 International

Original documentation designated CC BY-NC-ND 4.0 to extent rights owned. Attribution, noncommercial sharing of unchanged material; no distribution of adaptations under this license. Official legal code: https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.en . Third-party IP excluded; no patent or commercial manufacture permission implied.

Copyright © 2026 Maximillian C Smith
License: CC BY-NC-ND 4.0 International

# TAMA-1389RC v0.3
Compact 416-PM1 media SoC design draft. Extract ZIP and read MACHINIST_WORK_ORDER.md first, then ARCHITECTURE, PM1 map, instance CSV, ROM and power scale. No RTL, mask or CAD files supplied. Engineering workflow: SPICE/RTL simulation, FPGA scheduler tests, foundry-approved PDK layout and DRC/LVS/STA, package drawing and mechanical coupon approval. Not fabrication-ready.

## Contents
- ARCHITECTURE.md
- ARRAY_INSTANCES.csv
- LICENSE.md
- MACHINIST_WORK_ORDER.md
- PM1_TRANSISTOR_MAP.md
- POWER_SIZE_SCALE.md
- README.md
- REDUCTION_ROM.md

- DIMENSIONS_AND_TOLERANCES.md (new controlling proposed dimension schedule)
- INSPECTION_TEMPLATE.csv
