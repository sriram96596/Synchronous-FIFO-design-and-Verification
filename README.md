# Synchronous FIFO: Design and Verification

A parameterized First-In, First-Out (FIFO) buffer written in [Verilog / SystemVerilog]. Reads and writes use the same clock.

## Features

- Configurable data width and depth
- `full` and `empty` status flags
- Writes are blocked when the FIFO is full
- Reads are blocked when the FIFO is empty
- [Synchronous / Asynchronous] reset

## Block diagram

```
              +--------------------------+
 data_in ---> |                          | ---> data_out
 wr_en   ---> |     Synchronous FIFO     | ---> full
 rd_en   ---> |                          | ---> empty
 clk     ---> |  memory, wr_ptr, rd_ptr  |
 rst_n   ---> |                          |
              +--------------------------+
```

## Parameters

| Parameter    | Description               | Default |
|--------------|---------------------------|---------|
| `DATA_WIDTH` | Bits in each data word    | [8]     |
| `DEPTH`      | Number of words stored    | [16]    |

## Ports

| Port       | Direction | Description                  |
|------------|-----------|------------------------------|
| `clk`      | Input     | Clock                        |
| `rst_n`    | Input     | Active-low reset             |
| `wr_en`    | Input     | Write request                |
| `rd_en`    | Input     | Read request                 |
| `data_in`  | Input     | Data to be written           |
| `data_out` | Output    | Data read from the FIFO      |
| `full`     | Output    | High when no space is left   |
| `empty`    | Output    | High when there is no data   |

## How it works

The write pointer selects where the next word is stored. The read pointer selects the oldest word that has not been read. Each pointer advances after a successful operation and wraps around at the end of the memory.

**Full and empty detection** [keep only the method you used]:

- **Extra pointer bit:** the FIFO is empty when both pointers are equal. It is full when their most significant bits differ and the remaining bits match. This method assumes the depth is a power of two.
- **Counter:** a counter tracks the number of stored words. The FIFO is empty at 0 and full at `DEPTH`.

## Verification

Method: [directed testbench / self-checking testbench / SystemVerilog environment / UVM]

| Test case                        | Expected result                | Result      |
|----------------------------------|--------------------------------|-------------|
| Reset                            | `empty` = 1, `full` = 0        | [Pass/Fail] |
| Write, then read                 | Data comes out in order        | [Pass/Fail] |
| Fill the FIFO                    | `full` goes high               | [Pass/Fail] |
| Write while full                 | Stored data is unchanged       | [Pass/Fail] |
| Drain the FIFO                   | `empty` goes high              | [Pass/Fail] |
| Read while empty                 | Read pointer does not move     | [Pass/Fail] |
| Read and write together          | Order and count stay correct   | [Pass/Fail] |
| Pointer wrap-around              | No data lost or repeated       | [Pass/Fail] |

## Project structure

```
.
├── rtl/sync_fifo.v       # Design
├── tb/sync_fifo_tb.v     # Testbench
├── docs/waveform.png     # Simulation waveform
└── README.md
```

## How to run

Example using Icarus Verilog and GTKWave. Replace these steps if you used another simulator.

```bash
iverilog -g2012 -o fifo_sim rtl/sync_fifo.v tb/sync_fifo_tb.v
vvp fifo_sim
gtkwave dump.vcd   # requires $dumpfile("dump.vcd") and $dumpvars in the testbench
```

## Simulation waveform

![FIFO simulation waveform](docs/waveform.png)

## Future improvements

- Add `almost_full` and `almost_empty` flags
- Add SystemVerilog assertions and functional coverage
- Extend the design to an asynchronous FIFO with two clock domains

## Author

**Sriram Rongala**, aspiring VLSI Engineer
[LinkedIn](https://www.linkedin.com/in/sriram-rongala/)
