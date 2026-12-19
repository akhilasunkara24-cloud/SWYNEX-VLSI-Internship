# SWYNEX VLSI Internship - Task 2

## Project Title
Digital Controller using Verilog

## Objective
To design and simulate a simple digital controller using Verilog HDL.

## Inputs
- reset
- enable
- input_a
- input_b

## Output
- output_y

## Boolean Expression
Y = (~reset) & enable & input_a & input_b

## Tools Used
- EDA Playground
- Icarus Verilog Simulator

## Design Description
The output is HIGH only when reset is LOW and all the remaining inputs are HIGH. For all other binary input combinations, the output is LOW.

## Verification
All 16 possible binary input combinations were simulated using a Verilog testbench.

The simulation produced:
- One output HIGH.
- Fifteen outputs LOW.

## Files Included
- design.sv
- testbench.sv
- README.txt

## Conclusion
The digital controller was successfully implemented and simulated using Verilog HDL.
