# Hardware Description Language

“The two leading hardware description languages are SystemVerilog and VHDL.”
Here, more focus is given to SystemVerilog. Let’s start with the concept of module.

## Module - SystemVerilog
Two types of module type:

- **Behavioral style:** Describe **what the circuit does**. 
- **Structural style:** Describe **the components in the circuit and how they are connected**.

Both styles can describe the **same hardware**. They differ in how you express the design. Let’s look at this Boolean equation:

```
y = (a AND b) OR c
```
![Example1](Assets/HDL/example1.png)
**A. Behavioral Style:**

We haven’t explicitly placed an AND-gate component or an OR-gate component. We’ve described the **function**, and the synthesis tool determines hardware that implements it.

```systemverilog
module example_behavioral (
    input  logic a, b, c,
    output logic y
);

    assign y = (a & b) | c;

endmodule
```

**B. Structural Style:**

We describe the circuit as a collection of components connected together.

```systemverilog
module example_structural (
    input  logic a, b, c,
    output wire y
);

    wire and_result;

    and gate1 (and_result, a, b);
    or  gate2 (y, and_result, c);

endmodule
```

## Module : VHDL
In VHDL, a module is usually described using two parts:
1. An entity describes the circuit’s inputs and outputs.
2. An architecture describes what is inside the circuit or how it behaves.
Think of an entity as the outside of a component and an architecture as the description of what happens inside it.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity and_gate is
    port (
        a : in  STD_LOGIC;
        b : in  STD_LOGIC;
        y : out STD_LOGIC
    );
end entity and_gate;

architecture behavioral of and_gate is
begin
    y <= a and b;
end architecture behavioral;
```
The name behavioral is a name we chose for this architecture. VHDL does not treat the word as a special keyword.




