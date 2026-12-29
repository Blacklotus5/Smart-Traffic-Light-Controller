# Smart Traffic Light Controller

This repository contains a Verilog implementation of a 4-way traffic light controller finite state machine (FSM), a matching testbench, and a small shell script for running simulations with Icarus Verilog and GTKWave.

## Contents

- `Traffic.v` - 8-state FSM (`S0` to `S7`) driving four 3-bit light outputs (`L1` to `L4`) using sensor inputs (`T1` to `T4`, where `1` means vehicles are waiting).
- `Traffic_tb.v` - Testbench simulating the traffic light controller and dumping waveforms.
- `vscript.sh` - Compiles `<name>.v` and `<name>_tb.v` with `iverilog`, runs `vvp`, generates `<name>.vcd`, and opens GTKWave.

## How It Works

- Light encodings: `RED = 3'b100`, `ORANGE = 3'b010`, `GREEN = 3'b001`.
- Each road holds a green state (`S0`, `S2`, `S4`, `S6`) and moves to its orange state (`S1`, `S3`, `S5`, `S7`) after a 6-bit timer reaches `55` cycles, provided at least one other road reports waiting traffic.
- Each orange state lasts `5` cycles before advancing to the next road's green state.
- On `reset`, the state returns to `S0` and the timer clears to `0`.

## Requirements

- Icarus Verilog (`iverilog`, `vvp`)
- GTKWave (`gtkwave`)

On Debian or Ubuntu:

```bash
sudo apt install iverilog gtkwave
```

## How to Run

Using the helper script:

```bash
chmod +x vscript.sh
./vscript.sh Traffic
```

To run the simulation without opening GTKWave:

```bash
iverilog -o Traffic.out Traffic.v Traffic_tb.v && vvp Traffic.out && rm -f Traffic.out
```
