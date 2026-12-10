 CXX op_resolver_bridge.cc     op_resolver_bridge.o
  CXX schema_utils.cc   schema_utils.o
  CXX tflite.cc tflite.o
  CXX tflite_unit_tests.cc      tflite_unit_tests.o
  AS  crt0-vexriscv.S   crt0-vexriscv.o
  LD       software.elf
  OBJDUMP  software.elf.dis
  OBJDUMP  software.elf.sym
  OBJCOPY  software.bin
  IHEX     software.ihex
make[1]: Leaving directory '/home/kasunyah/CFU-mobilenetV2-base/proj/fused_cfu_with_mobilenetv2/build'
Running interactively on FPGA Board
# Load hook allows common_soc.py to provide board-specific changes to load.
make -C /home/kasunyah/CFU-mobilenetV2-base/soc -f /home/kasunyah/CFU-mobilenetV2-base/soc/common_soc.mk load_hook
make[1]: Entering directory '/home/kasunyah/CFU-mobilenetV2-base/soc'
MAKEFLAGS=-j8 /home/kasunyah/CFU-mobilenetV2-base/scripts/pyrun ./common_soc.py --output-dir build/digilent_nexys4ddr.fused_cfu_with_mobilenetv2 --csr-json build/digilent_nexys4ddr.fused_cfu_with_mobilenetv2/csr.json --cpu-cfu  /home/kasunyah/CFU-mobilenetV2-base/proj/fused_cfu_with_mobilenetv2/cfu.v --uart-baudrate 115200 --target digilent_nexys4ddr  --software-load --software-path /home/kasunyah/CFU-mobilenetV2-base/proj/fused_cfu_with_mobilenetv2/build/software.bin
make[1]: Leaving directory '/home/kasunyah/CFU-mobilenetV2-base/soc'
/home/kasunyah/CFU-mobilenetV2-base/soc/bin/litex_term --speed 115200  --kernel /home/kasunyah/CFU-mobilenetV2-base/proj/fused_cfu_with_mobilenetv2/build/software.bin /dev/ttyUSB1

        __   _ __      _  __
       / /  (_) /____ | |/_/
      / /__/ / __/ -_)>  <
     /____/_/\__/\__/_/|_|
   Build your hardware, easily!

 (c) Copyright 2012-2022 Enjoy-Digital
 (c) Copyright 2007-2015 M-Labs

 BIOS built on Oct  7 2026 12:17:17
 BIOS CRC passed (bf3ddf35)

 LiteX git sha1: b9a1fec30

--=============== SoC ==================--
CPU:            VexRiscv_FullCfu @ 75MHz
BUS:            WISHBONE 32-bit @ 4GiB
CSR:            32-bit data
ROM:            128KiB
SRAM:           8KiB
L2:             8KiB
SDRAM:          131072KiB 16-bit @ 300MT/s (CL-3 CWL-2)

--========== Initialization ============--
Initializing SDRAM @0x40000000...
Switching SDRAM to software control.
Read leveling:
  m0, b00: |00000000000000000000000000000000| delays: -
  m0, b01: |00000000000000000000000000000000| delays: -
  m0, b02: |11111111111100000000000000000000| delays: 06+-06
  m0, b03: |00000000000000111111111111111111| delays: 23+-09
  m0, b04: |00000000000000000000000000000000| delays: -
  m0, b05: |00000000000000000000000000000000| delays: -
  m0, b06: |00000000000000000000000000000000| delays: -
  m0, b07: |00000000000000000000000000000000| delays: -
  best: m0, b03 delays: 23+-09
  m1, b00: |00000000000000000000000000000000| delays: -
  m1, b01: |00000000000000000000000000000000| delays: -
  m1, b02: |11111111111100000000000000000000| delays: 06+-06
  m1, b03: |00000000000001111111111111111111| delays: 22+-09
  m1, b04: |00000000000000000000000000000000| delays: -
  m1, b05: |00000000000000000000000000000000| delays: -
  m1, b06: |00000000000000000000000000000000| delays: -
  m1, b07: |00000000000000000000000000000000| delays: -
  best: m1, b03 delays: 22+-09
Switching SDRAM to hardware control.
Memtest at 0x40000000 (2.0MiB)...
  Write: 0x40000000-0x40200000 2.0MiB     
   Read: 0x40000000-0x40200000 2.0MiB     
Memtest OK
Memspeed at 0x40000000 (Sequential, 2.0MiB)...
  Write speed: 25.3MiB/s
   Read speed: 34.0MiB/s

--============== Boot ==================--
Booting from serial...
Press Q or ESC to abort boot completely.
sL5DdSMmkekro
[LITEX-TERM] Received firmware download request from the device.
[LITEX-TERM] Uploading /home/kasunyah/CFU-mobilenetV2-base/proj/fused_cfu_with_mobilenetv2/build/software.bin to 0x40000000 (3009376 bytes)...
[LITEX-TERM] Upload calibration... (inter-frame: 10.00us, length: 64)
[LITEX-TERM] Upload complete (9.9KB/s).
[LITEX-TERM] Booting the device.
[LITEX-TERM] Done.
Executing booted program at 0x40000000

--============= Liftoff! ===============--
Hello, World!

CFU Playground
==============
 1: TfLM Models menu
 2: Functional CFU Tests
 3: Project menu
 4: Performance Counter Tests
 5: TFLite Unit Tests
 6: Benchmarks
 7: Util Tests
 8: Embench IoT
main> 1

Running TfLM Models menu

TfLM Models
===========
 1: Person Detection int8 model
 2: Mobile Net v2 models
 x: eXit to previous menu
models> 2

Running Mobile Net v2 models

========================================
 MobileNetV2 a0.35 INT8
 FUSED-CFU VERSION
========================================
Model             : mobilenetv2_a035_224_int8.tflite
Input             : embedded image
Resolution        : 224 x 224 x 3
External input    : UINT8
Internal compute  : INT8
External output   : FLOAT32
Classes           : 1000
Mode              : FUSED DSC CFU (Ex-Dw-Pr)
Accelerated op    : Ex->Dw->Pr inverted residual blocks
========================================

Loading MobileNetV2 model...
Error_reporter OK!
Input: 150528 bytes, 4 dims: 1 224 224 3

Model loaded successfully.

========================================
 Embedded Image Verification
========================================
Header length : 150528 bytes
Expected      : 150528 bytes
Size          : OK
RGB min       : 7
RGB max       : 238
RGB mean      : 181.321747
RGB FNV1a     : 0x2f2f2f01

First 30 RGB bytes:
185 188 193 185 188 193 186 189 194 186 189 194 187 190 195 186 189 194 186 189 194 187 190 195 188 191 196 188 191 196 

First 10 RGB pixels:
Pixel  0: R=185 G=188 B=193
Pixel  1: R=185 G=188 B=193
Pixel  2: R=186 G=189 B=194
Pixel  3: R=186 G=189 B=194
Pixel  4: R=187 G=190 B=195
Pixel  5: R=186 G=189 B=194
Pixel  6: R=186 G=189 B=194
Pixel  7: R=187 G=190 B=195
Pixel  8: R=188 G=191 B=196
Pixel  9: R=188 G=191 B=196

Input format verified:
  UINT8
  RGB
  224 x 224 x 3
  Raw bytes unchanged
========================================

Loading input image into TFLite...
Input tensor type: 3
Input tensor bytes: 150528
Copied 150528 RAW UINT8 bytes at 0x4030e2a0
Input image loaded successfully.

Running MobileNetV2 inference...
----------------------------------------
.......................................................................
"Event","Tag","Ticks"
0,QUANTIZE,767
1,CONV_2D,170322
2,DEPTHWISE_CONV_2D,130567
3,CONV_2D,39459
4,CONV_2D,7
5,PAD,2
6,DEPTHWISE_CONV_2D,6
7,CONV_2D,1201
8,CONV_2D,8
9,DEPTHWISE_CONV_2D,7
10,CONV_2D,548
11,ADD,2811
12,CONV_2D,7
13,PAD,1
14,DEPTHWISE_CONV_2D,6
15,CONV_2D,346
16,CONV_2D,8
17,DEPTHWISE_CONV_2D,7
18,CONV_2D,358
19,ADD,1424
20,CONV_2D,7
21,DEPTHWISE_CONV_2D,6
22,CONV_2D,356
23,ADD,1404
24,CONV_2D,9
25,PAD,1
26,DEPTHWISE_CONV_2D,8
27,CONV_2D,215
28,CONV_2D,8
29,DEPTHWISE_CONV_2D,6
30,CONV_2D,227
31,ADD,531
32,CONV_2D,7
33,DEPTHWISE_CONV_2D,6
34,CONV_2D,226
35,ADD,513
36,CONV_2D,8
37,DEPTHWISE_CONV_2D,7
38,CONV_2D,229
39,ADD,528
40,CONV_2D,8
41,DEPTHWISE_CONV_2D,7
42,CONV_2D,241
43,CONV_2D,8
44,DEPTHWISE_CONV_2D,7
45,CONV_2D,354
46,ADD,706
47,CONV_2D,8
48,DEPTHWISE_CONV_2D,7
49,CONV_2D,352
50,ADD,692
51,CONV_2D,7
52,PAD,1
53,DEPTHWISE_CONV_2D,7
54,CONV_2D,264
55,CONV_2D,7
56,DEPTHWISE_CONV_2D,7
57,CONV_2D,478
58,ADD,316
59,CONV_2D,7
60,DEPTHWISE_CONV_2D,7
61,CONV_2D,476
62,ADD,315
63,CONV_2D,8
64,DEPTHWISE_CONV_2D,7
65,CONV_2D,740
66,CONV_2D,100268
67,MEAN,12174
68,FULLY_CONNECTED,16508
69,SOFTMAX,2206
70,DEQUANTIZE,230
Perf counters not enabled.
   500M (    500495671 )  cycles total

========================================
 MobileNetV2 Classification Result
========================================

Output tensor : FLOAT32
Output size   : 1000 classes

First 20 FLOAT32 outputs:
  output[0] = 0 x 10^-6
  output[1] = 0 x 10^-6
  output[2] = 0 x 10^-6
  output[3] = 0 x 10^-6
  output[4] = 0 x 10^-6
  output[5] = 0 x 10^-6
  output[6] = 0 x 10^-6
  output[7] = 0 x 10^-6
  output[8] = 0 x 10^-6
  output[9] = 0 x 10^-6
  output[10] = 0 x 10^-6
  output[11] = 0 x 10^-6
  output[12] = 0 x 10^-6
  output[13] = 0 x 10^-6
  output[14] = 0 x 10^-6
  output[15] = 0 x 10^-6
  output[16] = 0 x 10^-6
  output[17] = 0 x 10^-6
  output[18] = 0 x 10^-6
  output[19] = 0 x 10^-6

Output statistics:
  Min  = 0 x 10^-6
  Max  = 507812 x 10^-6
  Mean = 972 x 10^-6

Top-1 class index : 285
Top-1 score       : 507812 x 10^-6

Prediction class index: 285
========================================

========================================
 Fused DSC CFU statistics
========================================
Blocks run on CFU     : 16 / 16
CFU jobs (START)      : 19
Row strips            : 18
CFU busy cycles       : 1837367   (hardware counter, compute only)
Fused-path CPU cycles : 6592310   (weights + input load + compute + read-back)

block  input        ->  out        hwcyc    cpucyc   strips
  0    112x112x8   ->  56x 56x8      156878   1218408  2
  1     56x 56x8   ->  56x 56x8      156878    549064  2
  2     56x 56x8   ->  28x 28x16      39247    343398  1
  3     28x 28x16  ->  28x 28x16     152143    354606  1
  4     28x 28x16  ->  28x 28x16     152143    353573  1
  5     28x 28x16  ->  14x 14x24      38079    209222  1
  6     14x 14x24  ->  14x 14x24      85119    222006  1
  7     14x 14x24  ->  14x 14x24      85119    220576  1
  8     14x 14x24  ->  14x 14x24      85119    223853  1
  9     14x 14x24  ->  14x 14x32      85127    235625  1
 10     14x 14x32  ->  14x 14x32     150983    350853  1
 11     14x 14x32  ->  14x 14x32     150983    349363  1
 12     14x 14x32  ->   7x  7x56      37817    259519  1
 13      7x  7x56  ->   7x  7x56     115433    478370  1
 14      7x  7x56  ->   7x  7x56     115433    476849  1
 15      7x  7x56  ->   7x  7x112    230866    747025  1
========================================

Inference completed.
---

TfLM Models
===========
 1: Person Detection int8 model
 2: Mobile Net v2 models
 x: eXit to previous menu
models> 