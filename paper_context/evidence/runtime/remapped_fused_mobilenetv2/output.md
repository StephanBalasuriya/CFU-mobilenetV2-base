  AS  crt0-vexriscv.S   crt0-vexriscv.o
  LD       software.elf
  OBJDUMP  software.elf.dis
  OBJDUMP  software.elf.sym
  OBJCOPY  software.bin
  IHEX     software.ihex
make[1]: Leaving directory '/home/kasunyah/CFU-mobilenetV2-base/proj/remapped_fused_cfu_with_mobilenetv2/build'
Running interactively on FPGA Board
# Load hook allows common_soc.py to provide board-specific changes to load.
make -C /home/kasunyah/CFU-mobilenetV2-base/soc -f /home/kasunyah/CFU-mobilenetV2-base/soc/common_soc.mk load_hook
make[1]: Entering directory '/home/kasunyah/CFU-mobilenetV2-base/soc'
MAKEFLAGS=-j8 /home/kasunyah/CFU-mobilenetV2-base/scripts/pyrun ./common_soc.py --output-dir build/digilent_nexys4ddr.remapped_fused_cfu_with_mobilenetv2 --csr-json build/digilent_nexys4ddr.remapped_fused_cfu_with_mobilenetv2/csr.json --cpu-cfu  /home/kasunyah/CFU-mobilenetV2-base/proj/remapped_fused_cfu_with_mobilenetv2/cfu.v --uart-baudrate 115200 --target digilent_nexys4ddr  --software-load --software-path /home/kasunyah/CFU-mobilenetV2-base/proj/remapped_fused_cfu_with_mobilenetv2/build/software.bin
make[1]: Leaving directory '/home/kasunyah/CFU-mobilenetV2-base/soc'
/home/kasunyah/CFU-mobilenetV2-base/soc/bin/litex_term --speed 115200  --kernel /home/kasunyah/CFU-mobilenetV2-base/proj/remapped_fused_cfu_with_mobilenetv2/build/software.bin /dev/ttyUSB1

        __   _ __      _  __
       / /  (_) /____ | |/_/
      / /__/ / __/ -_)>  <
     /____/_/\__/\__/_/|_|
   Build your hardware, easily!

 (c) Copyright 2012-2022 Enjoy-Digital
 (c) Copyright 2007-2015 M-Labs

 BIOS built on Dec 11 2026 11:04:54
 BIOS CRC passed (201efc63)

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
  m0, b02: |11111111111110000000000000000000| delays: 06+-06
  m0, b03: |00000000000000111111111111111111| delays: 23+-09
  m0, b04: |00000000000000000000000000000000| delays: -
  m0, b05: |00000000000000000000000000000000| delays: -
  m0, b06: |00000000000000000000000000000000| delays: -
  m0, b07: |00000000000000000000000000000000| delays: -
  best: m0, b03 delays: 23+-09
  m1, b00: |00000000000000000000000000000000| delays: -
  m1, b01: |00000000000000000000000000000000| delays: -
  m1, b02: |11111111111100000000000000000000| delays: 06+-06
  m1, b03: |00000000000000111111111111111111| delays: 22+-09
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
[LITEX-TERM] Uploading /home/kasunyah/CFU-mobilenetV2-base/proj/remapped_fused_cfu_with_mobilenetv2/build/software.bin to 0x40000000 (3014944 bytes)...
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
RGB min       : 0
RGB max       : 254
RGB mean      : 132.546715
RGB FNV1a     : 0xbe3b0c0b

First 30 RGB bytes:
173 178 76 173 178 76 173 178 76 174 179 77 174 179 77 174 179 77 174 179 77 174 179 77 174 179 77 174 179 77 

First 10 RGB pixels:
Pixel  0: R=173 G=178 B=76
Pixel  1: R=173 G=178 B=76
Pixel  2: R=173 G=178 B=76
Pixel  3: R=174 G=179 B=77
Pixel  4: R=174 G=179 B=77
Pixel  5: R=174 G=179 B=77
Pixel  6: R=174 G=179 B=77
Pixel  7: R=174 G=179 B=77
Pixel  8: R=174 G=179 B=77
Pixel  9: R=174 G=179 B=77

Input format verified:
  UINT8
  RGB
  224 x 224 x 3
  Raw bytes unchanged
========================================

Loading input image into TFLite...
Input tensor type: 3
Input tensor bytes: 150528
Copied 150528 RAW UINT8 bytes at 0x403a7cb0
Input image loaded successfully.

Running MobileNetV2 inference...
----------------------------------------
Run mode          : FUSED CFU blocks + layer remapping (stem, first block, head)
.......................................................................
"Event","Tag","Ticks"
0,QUANTIZE,771
1,CONV_2D,7485
2,DEPTHWISE_CONV_2D,10
3,CONV_2D,3871
4,CONV_2D,9
5,PAD,1
6,DEPTHWISE_CONV_2D,7
7,CONV_2D,1196
8,CONV_2D,10
9,DEPTHWISE_CONV_2D,8
10,CONV_2D,547
11,ADD,2808
12,CONV_2D,9
13,PAD,1
14,DEPTHWISE_CONV_2D,7
15,CONV_2D,347
16,CONV_2D,10
17,DEPTHWISE_CONV_2D,7
18,CONV_2D,358
19,ADD,1424
20,CONV_2D,9
21,DEPTHWISE_CONV_2D,7
22,CONV_2D,360
23,ADD,1413
24,CONV_2D,9
25,PAD,1
26,DEPTHWISE_CONV_2D,7
27,CONV_2D,216
28,CONV_2D,9
29,DEPTHWISE_CONV_2D,7
30,CONV_2D,226
31,ADD,527
32,CONV_2D,8
33,DEPTHWISE_CONV_2D,6
34,CONV_2D,226
35,ADD,512
36,CONV_2D,10
37,DEPTHWISE_CONV_2D,7
38,CONV_2D,229
39,ADD,523
40,CONV_2D,8
41,DEPTHWISE_CONV_2D,7
42,CONV_2D,241
43,CONV_2D,9
44,DEPTHWISE_CONV_2D,7
45,CONV_2D,351
46,ADD,714
47,CONV_2D,9
48,DEPTHWISE_CONV_2D,6
49,CONV_2D,351
50,ADD,711
51,CONV_2D,9
52,PAD,1
53,DEPTHWISE_CONV_2D,7
54,CONV_2D,263
55,CONV_2D,8
56,DEPTHWISE_CONV_2D,6
57,CONV_2D,476
58,ADD,317
59,CONV_2D,7
60,DEPTHWISE_CONV_2D,6
61,CONV_2D,475
62,ADD,322
63,CONV_2D,8
64,DEPTHWISE_CONV_2D,7
65,CONV_2D,739
66,CONV_2D,3350
67,MEAN,12075
68,FULLY_CONNECTED,16621
69,SOFTMAX,2205
70,DEQUANTIZE,236
Perf counters not enabled.
    64M (     64414975 )  cycles total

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
  Max  = 406250 x 10^-6
  Mean = 781 x 10^-6

Top-1 class index : 64
Top-1 score       : 406250 x 10^-6

Prediction class index: 64
========================================

========================================
 Fused DSC CFU statistics
========================================
Blocks run on CFU     : 16 / 16
CFU jobs (START)      : 19
Row strips            : 18
CFU busy cycles       : 1837367   (hardware counter, compute only)
Fused-path CPU cycles : 6592250   (weights + input load + compute + read-back)

block  input        ->  out        hwcyc    cpucyc   strips
  0    112x112x8   ->  56x 56x8      156878   1213965  2
  1     56x 56x8   ->  56x 56x8      156878    549481  2
  2     56x 56x8   ->  28x 28x16      39247    343692  1
  3     28x 28x16  ->  28x 28x16     152143    354942  1
  4     28x 28x16  ->  28x 28x16     152143    357700  1
  5     28x 28x16  ->  14x 14x24      38079    210089  1
  6     14x 14x24  ->  14x 14x24      85119    220780  1
  7     14x 14x24  ->  14x 14x24      85119    221703  1
  8     14x 14x24  ->  14x 14x24      85119    223161  1
  9     14x 14x24  ->  14x 14x32      85127    235998  1
 10     14x 14x32  ->  14x 14x32     150983    350131  1
 11     14x 14x32  ->  14x 14x32     150983    348416  1
 12     14x 14x32  ->   7x  7x56      37817    260365  1
 13      7x  7x56  ->   7x  7x56     115433    477620  1
 14      7x  7x56  ->   7x  7x56     115433    477557  1
 15      7x  7x56  ->   7x  7x112    230866    746650  1

Remapped layers on the same CFU (no hardware change): 3
  CFU busy cycles       : 2625259
  CPU cycles (all)      : 14909155
layer                     input          ->  out         hwcyc    cpucyc  jobs
stem 3x3 conv            224x224x3    -> 112x112x16     427107   7630730  13
depthwise+1x1 (block 0)  112x112x16   -> 112x112x8      426769   3949632  7
1x1 conv                   7x  7x112  ->   7x  7x1280  1771383   3328793  23
========================================

Inference completed.
---

TfLM Models
===========
 1: Person Detection int8 model
 2: Mobile Net v2 models
 x: eXit to previous menu
models> 