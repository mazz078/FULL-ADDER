# Full Adder using Verilog

## 📌 Project Overview

This project implements a **Full Adder** using Verilog HDL.

A full adder is a combinational digital circuit that adds three 1-bit binary inputs and produces a Sum and Carry output.

The three inputs are:

* A
* B
* Carry Input (Cin)

The outputs are:

* Sum
* Carry Output (Cout)

---

## 🎯 Objective

The objective of this project is to design and verify a Full Adder using Verilog HDL.

All possible combinations of the three input bits are tested using a Verilog testbench.

---

## 🛠️ Technologies Used

* Verilog HDL
* VS Code
* Icarus Verilog / ModelSim / QuestaSim
* GTKWave (optional)
* GitHub

---

## 📂 Project Structure

```text
Full-Adder/
│
├── README.md
├── src/
│   └── full_adder.v
├── testbench/
│   └── tb_full_adder.v
└── simulation/
    └── simulation_results.txt
```

---

## 🔢 Inputs and Outputs

| Signal | Description        |
| ------ | ------------------ |
| A      | First 1-bit input  |
| B      | Second 1-bit input |
| Cin    | Carry input        |
| Sum    | Addition result    |
| Cout   | Carry output       |

---

## 📋 Truth Table

| A | B | Cin | Sum | Cout |
| - | - | --- | --- | ---- |
| 0 | 0 | 0   | 0   | 0    |
| 0 | 0 | 1   | 1   | 0    |
| 0 | 1 | 0   | 1   | 0    |
| 0 | 1 | 1   | 0   | 1    |
| 1 | 0 | 0   | 1   | 0    |
| 1 | 0 | 1   | 0   | 1    |
| 1 | 1 | 0   | 0   | 1    |
| 1 | 1 | 1   | 1   | 1    |

---

## ⚙️ Boolean Expressions

### Sum

```text
Sum = A XOR B XOR Cin
```

### Carry

```text
Cout = AB + BCin + ACin
```

---

## 💻 Verilog Implementation

The Sum is implemented using XOR operations:

```verilog
assign sum = a ^ b ^ cin;
```

The Carry output is implemented using AND and OR operations:

```verilog
assign cout = (a & b) | (b & cin) | (a & cin);
```

---

## 🧪 Testbench

The testbench tests all **8 possible combinations** of:

```text
A
B
Cin
```

This provides complete input coverage for the Full Adder.

---

## ▶️ Simulation Using Icarus Verilog

Open the terminal inside the project directory.

### Compile

```bash
iverilog -o full_adder_sim src/full_adder.v testbench/tb_full_adder.v
```

### Run

```bash
vvp full_adder_sim
```

### Expected Output

```text
==============================================
              FULL ADDER TEST
==============================================
 A | B | CIN | SUM | COUT
----------------------------------------------
 0 | 0 |  0  |  0  |   0
 0 | 0 |  1  |  1  |   0
 0 | 1 |  0  |  1  |   0
 0 | 1 |  1  |  0  |   1
 1 | 0 |  0  |  1  |   0
 1 | 0 |  1  |  0  |   1
 1 | 1 |  0  |  0  |   1
 1 | 1 |  1  |  1  |   1
==============================================
```

---

## 📚 Concepts Demonstrated

* Binary addition
* Full adder
* XOR operation
* AND operation
* OR operation
* Combinational logic
* Boolean expressions
* Verilog operators
* Module instantiation
* Testbench development
* Functional verification

---

## 🚀 Future Improvements

This project can be extended to:

* 4-bit Ripple Carry Adder
* 8-bit Ripple Carry Adder
* Carry Look-Ahead Adder
* Carry Select Adder
* Parameterized Binary Adder
* FPGA implementation

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.

````

---

# 🧪 Run the simulation

Inside `Full-Adder`:

```bash
iverilog -o full_adder_sim src/full_adder.v testbench/tb_full_adder.v
````

Then:

```bash
vvp full_adder_sim
```

You should get **8/8 combinations correct**. ✅

### 🏆 Portfolio Progress

|     # | Project                              | Status |
| ----: | ------------------------------------ | :----: |
|     1 | Binary-Decimal-Hexadecimal Converter |    ✅   |
|     2 | 2:1 Multiplexer                      |    ✅   |
|     3 | 4:1 Multiplexer                      |    ✅   |
|     4 | 8:1 Multiplexer                      |    ✅   |
|     5 | 1:4 Demultiplexer                    |    ✅   |
|     6 | 1:8 Demultiplexer                    |    ✅   |
|     7 | Half Adder                           |    ✅   |
| **8** | **Full Adder**                       |   🔥   |
|     9 | Next project                         |    ⏳   |
|   ... | ...                                  |   ...  |
|    50 | Final project                        |   🎯   |

**Full Adder done → next is where we start combining these basic blocks into bigger circuits. 😈⚡**
```verilog id="4g1w7d"
`timescale 1ns/1ps

module full_adder (
    input  wire a,
    input  wire b,
    input  wire cin,
    output wire sum,
    output wire cout
);

    // Full Adder Logic
    assign sum  = a ^ b ^ cin;
    assign cout = (a & b) | (b & cin) | (a & cin);

endmodule
```
```verilog id="j0e4bh"
`timescale 1ns/1ps

module tb_full_adder;

    reg a;
    reg b;
    reg cin;

    wire sum;
    wire cout;

    // Instantiate the Design Under Test
    full_adder DUT (
        .a(a),
        .b(b),
        .cin(cin),
        .sum(sum),
        .cout(cout)
    );

    initial begin

        $display("==============================================");
        $display("              FULL ADDER TEST");
        $display("==============================================");
        $display(" A | B | CIN | SUM | COUT");
        $display("----------------------------------------------");

        // Test Case 1
        a = 0;
        b = 0;
        cin = 0;
        #10;
        $display(" %b | %b |  %b  |  %b  |   %b", a, b, cin, sum, cout);

        // Test Case 2
        a = 0;
        b = 0;
        cin = 1;
        #10;
        $display(" %b | %b |  %b  |  %b  |   %b", a, b, cin, sum, cout);

        // Test Case 3
        a = 0;
        b = 1;
        cin = 0;
        #10;
        $display(" %b | %b |  %b  |  %b  |   %b", a, b, cin, sum, cout);

        // Test Case 4
        a = 0;
        b = 1;
        cin = 1;
        #10;
        $display(" %b | %b |  %b  |  %b  |   %b", a, b, cin, sum, cout);

        // Test Case 5
        a = 1;
        b = 0;
        cin = 0;
        #10;
        $display(" %b | %b |  %b  |  %b  |   %b", a, b, cin, sum, cout);

        // Test Case 6
        a = 1;
        b = 0;
        cin = 1;
        #10;
        $display(" %b | %b |  %b  |  %b  |   %b", a, b, cin, sum, cout);

        // Test Case 7
        a = 1;
        b = 1;
        cin = 0;
        #10;
        $display(" %b | %b |  %b  |  %b  |   %b", a, b, cin, sum, cout);

        // Test Case 8
        a = 1;
        b = 1;
        cin = 1;
        #10;
        $display(" %b | %b |  %b  |  %b  |   %b", a, b, cin, sum, cout);

        $display("==============================================");

        $finish;

    end

endmodule
```
# FULL ADDER SIMULATION RESULTS

## A | B | CIN | SUM | COUT

0 | 0 |  0  |  0  |   0
0 | 0 |  1  |  1  |   0
0 | 1 |  0  |  1  |   0
0 | 1 |  1  |  0  |   1
1 | 0 |  0  |  1  |   0
1 | 0 |  1  |  0  |   1
1 | 1 |  0  |  0  |   1
1 | 1 |  1  |  1  |   1

==============================================
Simulation completed successfully.
==================================
