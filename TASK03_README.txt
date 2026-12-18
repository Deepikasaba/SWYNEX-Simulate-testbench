TASK 03 – SIMULATE TESTBENCH
Project: Digital Controller (SWYNEX VLSI Design Internship)
Tool: Xilinx Vivado 2022.2
Simulation type: Behavioral simulation

1. Objective
Simulate the digital controller and compare its observed output against expected results.

2. Design under test
The existing Task 02 digital_controller module was used without modification.
Boolean function:
output_y = (~reset) & enable & input_a & input_b

3. Input dataset
practice-data.csv contains 16 records and six fields:
case_id, reset, enable, input_a, input_b, expected_output.
data-dictionary.csv documents the fields. The supplied dataset contains binary values and no blank/missing fields.

4. Testbench execution
The testbench applies all 16 supplied records as test vectors and checks output_y against expected_output using case equality.
It also applies two additional synthetic four-state simulation tests:
- T17: input_a is driven to X to model an unknown/uninitialized input value.
- T18: input_a is driven to Z to model a high-impedance input, which violates the documented binary-input assumption.

Important limitation:
T17 is an unknown/uninitialized logic-value test, not a literal blank CSV-field parser test. The supplied CSV has no missing values. T18 is a four-state logic simulation test, not a physical electrical fault test.

5. Observed simulation result
According to the Vivado Tcl Console screenshot:
- T01–T16: PASS
- T17: PASS (expected X, observed X)
- T18: PASS (expected X, observed X)
- Total tests: 18
- PASS: 18
- FAIL: 0

A PASS for T17/T18 means the observed four-state value matched the testbench's expected X value; it does not mean X or Z is a valid binary input.

6. Evidence to include
Save screenshots from Vivado showing:
- Tcl Console with all T01–T18 results and the final PASS/FAIL summary.
- Waveform showing the applied input signals and output_y.
Also retain the original practice-data.csv, data-dictionary.csv, the Task 02 RTL source, and digital_controller_tb.v.

7. Reproducibility
Open the Task 02 Vivado project in Vivado 2022.2, ensure digital_controller and digital_controller_tb are included, set digital_controller_tb as the simulation top, and run Run Behavioral Simulation.

8. Limitations
This is a behavioral simulation using synthetic practice data. No hardware implementation or physical measurements are claimed.
