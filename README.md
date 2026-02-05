# RTL Pipeline Register (Valid/Ready Handshake)

This repository contains a synthesizable single-stage pipeline register implemented in SystemVerilog using a standard valid/ready handshake protocol.

## Features
- Supports backpressure
- Allows same-cycle push and pop
- Clean reset to empty state
- Fully synthesizable RTL

## Files
- `pipeline_reg.sv` - RTL implementation  
- `tb_pipeline_reg.sv` – Self-checking testbench  

## Usage
This module can be used between two handshake-based interfaces to buffer one data item and handle backpressure correctly.
