# Simulation of All Flip-Flops Using Blocking Statements

## EXP NO: 3.A – SIMULATION OF ALL FLIP-FLOPS USING BLOCKING STATEMENTS

### AIM

To design and simulate basic flip-flops (SR, D, JK, and T) using blocking statements in Verilog HDL, and verify their functionality through simulation in Vivado 2023.1.

### APPARATUS REQUIRED

- Vivado 2023.1
- Computer with HDL Simulator

### DESCRIPTION

Flip-flops are the basic memory elements in sequential circuits.

In this experiment, different types of flip-flops (SR, D, JK, T) are modeled using behavioral modeling with blocking assignment (`=`) inside the `always` block.

Blocking assignments execute sequentially in the given order, which makes it easier to describe simple synchronous circuits.

---

### PROCEDURE

1. Open Vivado 2023.1.
2. Create a New RTL Project (e.g., `FlipFlop_Simulation`).
3. Add Verilog source files for each flip-flop (SR, D, JK, T).
4. Add a testbench file to verify all flip-flops.
5. Run Behavioral Simulation.
6. Observe waveforms of inputs and outputs for each flip-flop.
7. Verify that outputs match the truth table.
8. Save results and capture simulation screenshots.

---

## 1. SR FLIP-FLOP (NON-BLOCKING)

### Verilog Code

```verilog
module sr_ff (
    input wire S,
    input wire R,
    input wire clk,
    output reg Q
);

    always @(posedge clk) begin
        case ({S, R})
            2'b00: Q <= Q;      // Hold
            2'b01: Q <= 1'b0;   // Reset
            2'b10: Q <= 1'b1;   // Set
            2'b11: Q <= 1'bx;   // Invalid condition
        endcase
    end

endmodule
```

### Testbench – SR Flip-Flop

```verilog
module sr_ff_tb;

    reg S, R, clk;
    wire Q;

    // Instantiate SR flip-flop
    sr_ff uut (
        .S(S),
        .R(R),
        .clk(clk),
        .Q(Q)
    );

    // Clock generation
    always #5 clk = ~clk;

    initial begin
        // Initialize
        clk = 0;
        S = 0;
        R = 0;

        // Monitor signals
        $monitor("Time=%0t | clk=%b S=%b R=%b Q=%b",
                  $time, clk, S, R, Q);

        // Hold
        #10 S = 0; R = 0;

        // Set
        #10 S = 1; R = 0;

        // Hold
        #10 S = 0; R = 0;

        // Reset
        #10 S = 0; R = 1;

        // Hold
        #10 S = 0; R = 0;

        // Invalid condition
        #10 S = 1; R = 1;

        #10 $finish;
    end

endmodule
```

### Simulation Output – SR Flip-Flop

<img width="1920" height="1080" alt="SR Flip-Flop Simulation Output" src="https://github.com/user-attachments/assets/4e2ec4b0-2e81-4760-959f-80c994cb968f" />

---

## 2. JK FLIP-FLOP (NON-BLOCKING)

### Verilog Code

```verilog
module jk_ff (
    input wire J,
    input wire K,
    input wire clk,
    output reg Q
);

    always @(posedge clk) begin
        case ({J, K})
            2'b00: Q <= Q;      // Hold
            2'b01: Q <= 1'b0;   // Reset
            2'b10: Q <= 1'b1;   // Set
            2'b11: Q <= ~Q;     // Toggle
        endcase
    end

endmodule
```

### Testbench – JK Flip-Flop

```verilog
module jk_ff_tb;

    reg J, K, clk;
    wire Q;

    // Instantiate JK flip-flop
    jk_ff uut (
        .J(J),
        .K(K),
        .clk(clk),
        .Q(Q)
    );

    // Clock generation
    always #5 clk = ~clk;

    initial begin
        clk = 0;
        J = 0;
        K = 0;

        $monitor("Time=%0t | clk=%b | J=%b | K=%b | Q=%b",
                  $time, clk, J, K, Q);

        // 00 -> Hold
        #10 J = 0; K = 0;

        // 10 -> Set
        #10 J = 1; K = 0;

        // 00 -> Hold
        #10 J = 0; K = 0;

        // 01 -> Reset
        #10 J = 0; K = 1;

        // 00 -> Hold
        #10 J = 0; K = 0;

        // 11 -> Toggle
        #10 J = 1; K = 1;

        // 11 -> Toggle again
        #10 J = 1; K = 1;

        #10 $finish;
    end

endmodule
```

### Simulation Output – JK Flip-Flop

<img width="1920" height="1080" alt="JK Flip-Flop Simulation Output" src="https://github.com/user-attachments/assets/1fdac0c9-b7fc-4d0f-942a-aa3492988e55" />

---

## 3. D FLIP-FLOP (NON-BLOCKING)

### Verilog Code

```verilog
module d_ff (
    input wire d,
    input wire clk,
    output reg Q
);

    always @(posedge clk) begin
        Q <= d;
    end

endmodule
```

### Testbench – D Flip-Flop

```verilog
module d_ff_tb;

    reg d, clk;
    wire Q;

    // Instantiate D flip-flop
    d_ff uut (
        .d(d),
        .clk(clk),
        .Q(Q)
    );

    // Clock generation
    always #5 clk = ~clk;

    initial begin
        clk = 0;
        d = 0;

        $monitor("Time=%0t | clk=%b | D=%b | Q=%b",
                  $time, clk, d, Q);

        // D = 0
        #10 d = 0;

        // D = 1
        #10 d = 1;

        // D = 0
        #10 d = 0;

        // D = 1
        #10 d = 1;

        // D = 0
        #10 d = 0;

        #10 $finish;
    end

endmodule
```

### Simulation Output – D Flip-Flop

<img width="1920" height="1080" alt="D Flip-Flop Simulation Output" src="https://github.com/user-attachments/assets/3b14462b-1183-4f34-97b3-129415075909" />

---

## 4. T FLIP-FLOP (NON-BLOCKING)

### Verilog Code

```verilog
module t_ff (
    input wire T,
    input wire clk,
    output reg Q
);

    always @(posedge clk) begin
        if (T == 1'b0)
            Q <= Q;       // Hold
        else
            Q <= ~Q;      // Toggle
    end

endmodule
```

### Testbench – T Flip-Flop

```verilog
module t_ff_tb;

    reg T, clk;
    wire Q;

    // Instantiate T flip-flop
    t_ff uut (
        .T(T),
        .clk(clk),
        .Q(Q)
    );

    // Clock generation
    always #5 clk = ~clk;

    initial begin
        clk = 0;
        T = 0;

        $monitor("Time=%0t | clk=%b | T=%b | Q=%b",
                  $time, clk, T, Q);

        // T = 0 -> Hold
        #10 T = 0;

        // T = 1 -> Toggle
        #10 T = 1;

        // T = 1 -> Toggle
        #10 T = 1;

        // T = 0 -> Hold
        #10 T = 0;

        // T = 1 -> Toggle
        #10 T = 1;

        #10 $finish;
    end

endmodule
```

### Simulation Output – T Flip-Flop

<img width="1920" height="1080" alt="T Flip-Flop Simulation Output" src="https://github.com/user-attachments/assets/39aaae38-260c-4090-b574-338419a400dd" />

---

## RESULT

All flip-flops (SR, D, JK, T) were successfully simulated using non-blocking statements in Verilog HDL. The outputs matched the expected truth table values, demonstrating correct sequential behavior.
