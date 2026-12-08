Results behind post 1: Verilator Labs 2026.02 launch build, bundled Z3 4.15.4, 1000 calls x 3 seeds per back-end, x86_64 Linux, 2026-12-01 (`make compare SEEDS=3`).

# dvs vs smt

### 01-bus-transaction

1000 calls x 3 seeds per back-end.

| Back-end | Unsat | Bad | ms/call | Slowest call (ms) | Wall s/run | Seeds differ |
|---|---|---|---|---|---|---|
| dvs | 0 | 0 | 0.000681 | 0.081 | 0.00479 | yes |
| smt | 0 | 0 | 2.38 | 376 | 2.39 | yes |

Solver time per call: dvs is 3497.3x faster than smt.

Distinct values per field in 1000 calls (mean over seeds):

| Field | dvs | smt |
|---|---|---|
| word_addr | 993 | 962 |
| burst_len | 251 | 232 |
| beat_size | 4 | 4 |
| end_addr | 995 | 979 |

### 02-mem-map

1000 calls x 3 seeds per back-end.

| Back-end | Unsat | Bad | ms/call | Slowest call (ms) | Wall s/run | Seeds differ |
|---|---|---|---|---|---|---|
| dvs | 0 | 0 | 1.77 | 3.02 | 1.78 | yes |
| smt | 0 | 0 | 8.21 | 1.51e+03 | 8.24 | yes |

Solver time per call: dvs is 4.6x faster than smt.

Distinct values per field in 1000 calls (mean over seeds):

| Field | dvs | smt |
|---|---|---|
| base0 | 554 | 401 |
| base1 | 560 | 354 |
| base2 | 567 | 346 |
| base3 | 580 | 320 |
| base4 | 573 | 309 |
| base5 | 584 | 359 |
| base6 | 579 | 351 |
| base7 | 530 | 329 |
| size0 | 962 | 501 |
| size1 | 956 | 494 |
| size2 | 960 | 496 |
| size3 | 955 | 505 |
| size4 | 954 | 469 |
| size5 | 960 | 477 |
| size6 | 959 | 493 |
| size7 | 969 | 481 |

### 03-mul-div-64

1000 calls x 3 seeds per back-end.

| Back-end | Unsat | Bad | ms/call | Slowest call (ms) | Wall s/run | Seeds differ |
|---|---|---|---|---|---|---|
| dvs | 0 | 0 | 0.000784 | 0.067 | 0.00426 | yes |
| smt | 0 | 0 | 49.4 | 6.01e+03 | 49.4 | yes |

Solver time per call: dvs is 62966.3x faster than smt.

Distinct values per field in 1000 calls (mean over seeds):

| Field | dvs | smt |
|---|---|---|
| a | 1000 | 995 |
| b | 993 | 208 |
| p | 1000 | 999 |

### 04-dist-state

1000 calls x 3 seeds per back-end.

| Back-end | Unsat | Bad | ms/call | Slowest call (ms) | Wall s/run | Seeds differ |
|---|---|---|---|---|---|---|
| dvs | 0 | 0 | 0.00268 | 0.089 | 0.00602 | yes |
| smt | 0 | 0 | 0.88 | 8.72 | 0.887 | yes |

Solver time per call: dvs is 328.2x faster than smt.

Distinct values per field in 1000 calls (mean over seeds):

| Field | dvs | smt |
|---|---|---|
| stress | 4 | 4 |
| kind | 4 | 4 |
| len | 64 | 64 |

### 05-array-sum

1000 calls x 3 seeds per back-end.

| Back-end | Unsat | Bad | ms/call | Slowest call (ms) | Wall s/run | Seeds differ |
|---|---|---|---|---|---|---|
| dvs | 0 | 0 | 0.0811 | 2.58 | 0.088 | yes |
| smt | 0 | 0 | 17.2 | 33.6 | 34.4 | yes |

Solver time per call: dvs is 211.7x faster than smt.

Distinct values per field in 1000 calls (mean over seeds):

| Field | dvs | smt |
|---|---|---|
| size | 9 | 9 |
| sum | 1 | 1 |
| e0 | 100 | 99 |
| e1 | 99 | 99 |
| e2 | 100 | 100 |
| e3 | 100 | 99 |

### 06-soft

1000 calls x 3 seeds per back-end.

| Back-end | Unsat | Bad | ms/call | Slowest call (ms) | Wall s/run | Seeds differ |
|---|---|---|---|---|---|---|
| dvs | 0 | 0 | 0.00412 | 0.079 | 0.00761 | yes |
| smt | 0 | 0 | 1.19 | 8.84 | 1.2 | yes |

Solver time per call: dvs is 290.0x faster than smt.

Distinct values per field in 1000 calls (mean over seeds):

| Field | dvs | smt |
|---|---|---|
| call | 2 | 2 |
| len | 72 | 72 |
| burst | 6 | 6 |
| addr | 984 | 986 |

### 07-solve-before-randc

1000 calls x 3 seeds per back-end.

| Back-end | Unsat | Bad | ms/call | Slowest call (ms) | Wall s/run | Seeds differ |
|---|---|---|---|---|---|---|
| dvs | 0 | 0 | 0.000735 | 0.097 | 0.00435 | yes |
| smt | 0 | 0 | 2.35 | 12.5 | 2.36 | yes |

Solver time per call: dvs is 3198.5x faster than smt.

Distinct values per field in 1000 calls (mean over seeds):

| Field | dvs | smt |
|---|---|---|
| mode | 3 | 2 |
| addr | 661 | 929 |
| tag | 16 | 16 |

### 08-riscv-instr

1000 calls x 3 seeds per back-end.

| Back-end | Unsat | Bad | ms/call | Slowest call (ms) | Wall s/run | Seeds differ |
|---|---|---|---|---|---|---|
| dvs | 0 | 0 | 0.024 | 0.402 | 0.0285 | yes |
| smt | 0 | 0 | 9.55 | 56.1 | 9.57 | yes |

Solver time per call: dvs is 397.9x faster than smt.

Distinct values per field in 1000 calls (mean over seeds):

| Field | dvs | smt |
|---|---|---|
| fmt | 2 | 2 |
| opcode | 2 | 2 |
| funct3 | 8 | 4 |
| funct7 | 3 | 3 |
| rd | 28 | 28 |
| rs1 | 27 | 29 |
| rs2 | 32 | 32 |
| imm | 409 | 76 |
| word | 999 | 995 |

### 09-soc-mem-map

1000 calls x 3 seeds per back-end.

| Back-end | Unsat | Bad | ms/call | Slowest call (ms) | Wall s/run | Seeds differ |
|---|---|---|---|---|---|---|
| dvs | 0 | 0 | 0.00619 | 0.114 | 0.0104 | yes |
| smt | 0 | 0 | 12.9 | 2.03e+03 | 12.9 | yes |

Solver time per call: dvs is 2082.3x faster than smt.

Distinct values per field in 1000 calls (mean over seeds):

| Field | dvs | smt |
|---|---|---|
| boot_base | 934 | 597 |
| boot_size | 941 | 631 |
| boot_end | 967 | 825 |
| sram_base | 976 | 714 |
| sram_size | 950 | 663 |
| sram_end | 972 | 848 |
| periph_base | 967 | 746 |
| periph_size | 943 | 657 |
| periph_end | 967 | 838 |
| dma_base | 932 | 720 |
| dma_size | 979 | 737 |
| dma_end | 979 | 880 |
