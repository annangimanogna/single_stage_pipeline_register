# single_stage_pipeline_register
# Single-Stage Pipeline Register (Valid/Ready Handshake)

This repository contains a SystemVerilog implementation of a single-stage pipeline register that uses a standard valid/ready interface.  
The design is fully synthesizable, supports backpressure correctly, and initializes to an empty state after reset.

## Features
- Synthesizable RTL implementation
- Safe handling of downstream stalls
- Prevents data loss and duplication
- Configurable data width
- Includes a basic verification testbench

## Run Simulation Online
You can simulate the design and inspect waveforms here:

👉 https://www.edaplayground.com/x/dDAi

## Files
- `pipeline_reg.sv` — Design module  
- `tb.sv` — Testbench for functional checking
- ##  Specifications of the Single-Stage Pipeline Register
![Design Specification](design_specification_register.jpeg)

##  Conceptual Doubts Explored

### ❓ Why is a flag used along with a data register?
A data register only holds bits and cannot indicate whether the stored value is meaningful or leftover from reset or previous cycles.  
An additional flag is used to track whether valid data is currently present. This helps control handshake signaling and prevents incorrect transfers.


### ❓ Is this module similar to a FIFO?
It shares the idea of temporary storage and flow control, and can be viewed as equivalent to a FIFO with depth one.  
However, its main purpose is pipeline staging and timing improvement, whereas a FIFO typically provides deeper buffering between modules running at different rates.




## Author
ANNANGI MANOGNA
