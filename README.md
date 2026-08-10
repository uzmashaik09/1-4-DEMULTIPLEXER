# 1:4 Demultiplexer using Verilog

## 📌 Project Overview

This project implements a **1:4 Demultiplexer (DEMUX)** using Verilog HDL.

A demultiplexer is a combinational circuit that takes one input signal and routes it to one of multiple output lines based on the select inputs.

A 1:4 DEMUX contains:

* One data input
* Two select inputs
* Four outputs

---

## 🎯 Objective

The objective of this project is to design and verify a 1:4 demultiplexer using Verilog HDL.

The design is tested using a dedicated Verilog testbench.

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
1-to-4-Demultiplexer/
│
├── README.md
├── src/
│   └── demux_1to4.v
├── testbench/
│   └── tb_demux_1to4.v
└── simulation/
    └── simulation_results.txt
```

---

## 🔢 Inputs and Outputs

| Signal | Description   |
| ------ | ------------- |
| D      | Data input    |
| S1, S0 | Select inputs |
| Y0     | Output 0      |
| Y1     | Output 1      |
| Y2     | Output 2      |
| Y3     | Output 3      |

---

## 📋 Truth Table

| D | S1 | S0 | Y3 | Y2 | Y1 | Y0 |
| - | -- | -- | -- | -- | -- | -- |
| 0 | 0  | 0  | 0  | 0  | 0  | 0  |
| 0 | 0  | 1  | 0  | 0  | 0  | 0  |
| 0 | 1  | 0  | 0  | 0  | 0  | 0  |
| 0 | 1  | 1  | 0  | 0  | 0  | 0  |
| 1 | 0  | 0  | 0  | 0  | 0  | 1  |
| 1 | 0  | 1  | 0  | 0  | 1  | 0  |
| 1 | 1  | 0  | 0  | 1  | 0  | 0  |
| 1 | 1  | 1  | 1  | 0  | 0  | 0  |

---

## ⚙️ Operation

The select lines determine which output receives the input data.

```text
S1 S0

00 → Y0 = D
01 → Y1 = D
10 → Y2 = D
11 → Y3 = D
```

All other outputs remain `0`.

---

## 💻 Verilog Implementation

The design uses a `case` statement inside an `always @(*)` block.

The outputs are first cleared:

```verilog
y = 4'b0000;
```

Then the selected output is assigned the input:

```verilog
case (sel)

    2'b00: y[0] = d;
    2'b01: y[1] = d;
    2'b10: y[2] = d;
    2'b11: y[3] = d;

endcase
```

---

## 🧪 Testbench

The testbench verifies:

* All four select combinations
* Data input `0`
* Data input `1`

A total of **8 test cases** are performed.

---

## ▶️ Simulation Using Icarus Verilog

Open the terminal inside the project directory.

### Compile

```bash
iverilog -o demux_sim src/demux_1to4.v testbench/tb_demux_1to4.v
```

### Run

```bash
vvp demux_sim
```

### Expected Output

```text
==============================================
             1:4 DEMULTIPLEXER
==============================================
 D | S1 S0 | Y3 Y2 Y1 Y0
----------------------------------------------
 0 |  00  |   0000
 0 |  01  |   0000
 0 |  10  |   0000
 0 |  11  |   0000
 1 |  00  |   0001
 1 |  01  |   0010
 1 |  10  |   0100
 1 |  11  |   1000
==============================================
```

---

## 📚 Concepts Demonstrated

* Demultiplexer
* Combinational logic
* Select lines
* `case` statement
* `always @(*)`
* Verilog `reg`
* Module instantiation
* Testbench development
* Functional verification
* Digital simulation

---

## 🚀 Future Improvements

This project can be extended to:

* 1:8 Demultiplexer
* 1:16 Demultiplexer
* Gate-level DEMUX
* Hierarchical DEMUX design
* FPGA implementation

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.
```verilog
`timescale 1ns/1ps

module demux_1to4 (
    input  wire d,
    input  wire [1:0] sel,
    output reg  [3:0] y
);

    always @(*) begin

        // Default: all outputs OFF
        y = 4'b0000;

        case (sel)
            2'b00: y[0] = d;
            2'b01: y[1] = d;
            2'b10: y[2] = d;
            2'b11: y[3] = d;
        endcase

    end

endmodule
```
```verilog
`timescale 1ns/1ps

module tb_demux_1to4;

    reg d;
    reg [1:0] sel;

    wire [3:0] y;

    // Instantiate the Design Under Test
    demux_1to4 DUT (
        .d(d),
        .sel(sel),
        .y(y)
    );

    initial begin

        $display("==============================================");
        $display("             1:4 DEMULTIPLEXER");
        $display("==============================================");
        $display(" D | S1 S0 | Y3 Y2 Y1 Y0");
        $display("----------------------------------------------");

        // D = 0

        d = 1'b0;

        sel = 2'b00;
        #10;
        $display(" %b |  %b  |   %b", d, sel, y);

        sel = 2'b01;
        #10;
        $display(" %b |  %b  |   %b", d, sel, y);

        sel = 2'b10;
        #10;
        $display(" %b |  %b  |   %b", d, sel, y);

        sel = 2'b11;
        #10;
        $display(" %b |  %b  |   %b", d, sel, y);


        // D = 1

        d = 1'b1;

        sel = 2'b00;
        #10;
        $display(" %b |  %b  |   %b", d, sel, y);

        sel = 2'b01;
        #10;
        $display(" %b |  %b  |   %b", d, sel, y);

        sel = 2'b10;
        #10;
        $display(" %b |  %b  |   %b", d, sel, y);

        sel = 2'b11;
        #10;
        $display(" %b |  %b  |   %b", d, sel, y);

        $display("==============================================");

        $finish;

    end

endmodule
```
# 1:4 DEMULTIPLEXER SIMULATION RESULTS

D = 0

Select = 00 → Output = 0000
Select = 01 → Output = 0000
Select = 10 → Output = 0000
Select = 11 → Output = 0000

D = 1

Select = 00 → Output = 0001
Select = 01 → Output = 0010
Select = 10 → Output = 0100
Select = 11 → Output = 1000

==============================================
Simulation completed successfully.
==================================
