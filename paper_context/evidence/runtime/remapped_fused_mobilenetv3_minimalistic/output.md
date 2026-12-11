AS  crt0-vexriscv.S   crt0-vexriscv.o
  LD       software.elf
  OBJDUMP  software.elf.dis
  OBJDUMP  software.elf.sym
  OBJCOPY  software.bin
  IHEX     software.ihex
make[1]: Leaving directory '/home/kasunyah/CFU-mobilenetV2-base/proj/remapped_mobilenetv3_minimalistic_cfu_fused/build'
Running interactively on FPGA Board
# Load hook allows common_soc.py to provide board-specific changes to load.
make -C /home/kasunyah/CFU-mobilenetV2-base/soc -f /home/kasunyah/CFU-mobilenetV2-base/soc/common_soc.mk load_hook
make[1]: Entering directory '/home/kasunyah/CFU-mobilenetV2-base/soc'
MAKEFLAGS=-j8 /home/kasunyah/CFU-mobilenetV2-base/scripts/pyrun ./common_soc.py --output-dir build/digilent_nexys4ddr.remapped_mobilenetv3_minimalistic_cfu_fused --csr-json build/digilent_nexys4ddr.remapped_mobilenetv3_minimalistic_cfu_fused/csr.json --cpu-cfu  /home/kasunyah/CFU-mobilenetV2-base/proj/remapped_mobilenetv3_minimalistic_cfu_fused/cfu.v --uart-baudrate 115200 --target digilent_nexys4ddr  --software-load --software-path /home/kasunyah/CFU-mobilenetV2-base/proj/remapped_mobilenetv3_minimalistic_cfu_fused/build/software.bin
make[1]: Leaving directory '/home/kasunyah/CFU-mobilenetV2-base/soc'
/home/kasunyah/CFU-mobilenetV2-base/soc/bin/litex_term --speed 115200  --kernel /home/kasunyah/CFU-mobilenetV2-base/proj/remapped_mobilenetv3_minimalistic_cfu_fused/build/software.bin /dev/ttyUSB2

        __   _ __      _  __
       / /  (_) /____ | |/_/
      / /__/ / __/ -_)>  <
     /____/_/\__/\__/_/|_|
   Build your hardware, easily!

 (c) Copyright 2012-2022 Enjoy-Digital
 (c) Copyright 2007-2015 M-Labs

 BIOS built on Dec 11 2026 11:37:59
 BIOS CRC passed (8f586585)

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
[LITEX-TERM] Uploading /home/kasunyah/CFU-mobilenetV2-base/proj/remapped_mobilenetv3_minimalistic_cfu_fused/build/software.bin to 0x40000000 (3425120 bytes)...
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
 MobileNetV3-small (minimalistic) INT8
 FUSED-CFU VERSION (3x3 depthwise, ReLU)
========================================
Model             : mobilenetv3_small_minimalistic_int8.tflite (percentile-calibrated int8)
Input             : embedded image
Resolution        : 224 x 224 x 3
External input    : UINT8 (converted to INT8 by -128)
Internal compute  : INT8
External output   : INT8 softmax
Classes           : 1000
Mode              : FUSED DSC CFU (Ex-Dw-Pr, K=3)
Accelerated op    : Ex->Dw->Pr inverted residual blocks
========================================

Loading MobileNetV3 model...
Error_reporter OK!
Input: 150528 bytes, 4 dims: 1 224 224 3

Model loaded successfully.

========================================
 Embedded Image Verification
========================================
Header length : 150528 bytes
Expected      : 150528 bytes
Size check    : OK
RGB Min       : 0
RGB Max       : 254
RGB Mean      : 132546715 x 10^-6
RGB FNV1a     : 0xbe3b0c0b

Loading input image into TFLite...
Input tensor type: 9
Input tensor bytes: 150528
Converted 150528 UINT8 bytes -> INT8 at 0x40409f90
Input image loaded successfully.

Running MobileNetV3 inference...
----------------------------------------
Run mode          : FUSED CFU blocks + layer remapping (stem, first block, head)
...............................................
"Event","Tag","Ticks"
0,MUL,11910
1,ADD,23019
2,CONV_2D,7469
3,DEPTHWISE_CONV_2D,10
4,CONV_2D,1968
5,CONV_2D,11
6,DEPTHWISE_CONV_2D,7
7,CONV_2D,638
8,CONV_2D,11
9,DEPTHWISE_CONV_2D,7
10,CONV_2D,495
11,ADD,2066
12,CONV_2D,11
13,DEPTHWISE_CONV_2D,7
14,CONV_2D,306
15,CONV_2D,14
16,DEPTHWISE_CONV_2D,7
17,CONV_2D,512
18,ADD,880
19,CONV_2D,10
20,DEPTHWISE_CONV_2D,6
21,CONV_2D,511
22,ADD,882
23,CONV_2D,13
24,DEPTHWISE_CONV_2D,6
25,CONV_2D,322
26,CONV_2D,14
27,DEPTHWISE_CONV_2D,8
28,CONV_2D,412
29,ADD,1049
30,CONV_2D,13
31,DEPTHWISE_CONV_2D,8
32,CONV_2D,619
33,CONV_2D,12
34,DEPTHWISE_CONV_2D,7
35,CONV_2D,1606
36,ADD,523
37,CONV_2D,14
38,DEPTHWISE_CONV_2D,6
39,CONV_2D,1606
40,ADD,533
41,CONV_2D,1364
42,MEAN,6623
43,CONV_2D,7518
44,CONV_2D,12392
45,RESHAPE,14
46,SOFTMAX,2305
Perf counters not enabled.
    90M (     89980440 )  cycles total

========================================
 MobileNetV3 Classification Result
========================================
Output tensor : INT8 [1,1000], probability = (q + 128) / 256

Output statistics:
  Min  = 0 x 10^-6
  Max  = 597656 x 10^-6
  Mean = 964 x 10^-6

Top-1 class index : 64
Top-1 score       : 597656 x 10^-6
Top-1 class name  : green_mamba

Top-5 classes:
  #1    64  green_mamba                597656 x 10^-6
  #2    47  African_chameleon          214843 x 10^-6
  #3    55  green_snake                54687 x 10^-6
  #4    59  vine_snake                 39062 x 10^-6
  #5    63  Indian_cobra               15625 x 10^-6

First 20 outputs:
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

========================================
 Fused DSC CFU statistics
========================================
Blocks run on CFU     : 10 / 10   (0 with 5x5 depthwise, 0 with squeeze-and-excite)
CFU jobs (START)      : 15
Row strips            : 12
CFU busy cycles       : 2664689   (hardware counter, compute only)
Fused-path CPU cycles : 7079636   (weights + input load + compute + read-back)

block  K SE  input        ->  out        hwcyc    cpucyc   strips
  0    3 --    56x 56x16  ->  28x 28x24     114598    642735  2
  1    3 --    28x 28x24  ->  28x 28x24     208678    495228  2
  2    3 --    28x 28x24  ->  14x 14x40      56923    300708  1
  3    3 --    14x 14x40  ->  14x 14x40     235675    512465  1
  4    3 --    14x 14x40  ->  14x 14x40     235675    511393  1
  5    3 --    14x 14x40  ->  14x 14x48     118083    317454  1
  6    3 --    14x 14x48  ->  14x 14x48     169827    408751  1
  7    3 --    14x 14x48  ->   7x  7x96     169722    623270  1
  8    3 --     7x  7x96  ->   7x  7x96     677754   1634350  1
  9    3 --     7x  7x96  ->   7x  7x96     677754   1633282  1

Remapped layers on the same CFU (no hardware change): 3
  CFU busy cycles       : 1157178
  CPU cycles (all)      : 10922840
layer                     input          ->  out         hwcyc    cpucyc  jobs
stem 3x3 conv            224x224x3    -> 112x112x16     427263   7612717  13
depthwise+1x1 (block 0)  112x112x16   ->  56x 56x16     106860   1995936  4
1x1 conv                   7x  7x96   ->   7x  7x576    623055   1314187  11
========================================

Inference completed.
---

TfLM Models
===========
 1: Person Detection int8 model
 2: Mobile Net v2 models
 x: eXit to previous menu
models> 