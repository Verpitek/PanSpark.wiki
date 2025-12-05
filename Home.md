# PanSpark Language Guide

PanSpark is a low-level assembly-like language that runs on a virtual machine with support for registers, memory, arithmetic operations, and control flow. This guide covers all available operations and how to use them.

## Table of Contents

1. [Core Concepts](#core-concepts)
2. [Memory Model](#memory-model)
3. [Basic Operations](#basic-operations)
4. [Arithmetic Operations](#arithmetic-operations)
5. [Control Flow](#control-flow)
6. [Utility Operations](#utility-operations)
7. [Examples](#examples)

## Core Concepts

PanSpark is an instruction-based language where each line contains a single operation. Operations work with:
- **Registers** (r0, r1, r2, ...): General-purpose storage for computations
- **Machine Registers** (x0, x1, x2, ...): Storage for machine-specific commands and hardware interactions
- **Literals**: Constant numeric values
- **Labels**: Named jump destinations

**Note:** r and x registers are completely identical in performance and functionality. The only difference is semantic—use r registers for general computation and x registers for machine-specific commands like GPIO control.

### Syntax Rules

- Comments must be on their own line starting with `//` (inline comments are not allowed)
- Empty lines are ignored
- Instructions are case-sensitive (use uppercase)
- Use `>>` to denote the destination of an operation
- Whitespace separates tokens

## Memory Model

PanSpark provides two types of storage with identical performance and functionality:

### Registers (r0, r1, r2, ...)
- General-purpose storage for computations
- Used for temporary values and arithmetic operations
- Accessed via `r` prefix followed by a number (e.g., `r0`, `r5`)

### Machine Registers (x0, x1, x2, ...)
- General-purpose storage for machine-specific commands and hardware interactions
- Used for GPIO, sensors, actuators, and other machine control operations
- Accessed via `x` prefix followed by a number (e.g., `x0`, `x10`)
- Functionally identical to regular registers, but semantically reserved for hardware control

**Note:** r and x registers are completely identical in performance and functionality. The distinction is purely semantic—use r registers for general computation and x registers for machine-specific commands.

### Arguments

Most operations accept three types of arguments:
- **Literals**: Direct numbers (e.g., `10`, `42`)
- **Registers**: Values stored in registers (e.g., `r0`, `r1`)
- **Memory**: Values stored in machine memory (e.g., `x0`, `x1`)

## Basic Operations

### SET - Store a Value

**Syntax:** `SET <value> >> <destination>`

Stores a value into a register or memory location.

**Examples:**
```
// Store 10 in register r0
SET 10 >> r0
// Copy value from r0 to memory x5
SET r0 >> x5
// Store 100 in memory x0
SET 100 >> x0
```

### PRINT - Output a Value

**Syntax:** `PRINT <value>`

Outputs a value to the console. Value can be a literal, register, or memory location.

**Examples:**
```
// Print the number 42
PRINT 42
// Print the value stored in r0
PRINT r0
// Print the value stored in memory x3
PRINT x3
```

### ADD - Addition

**Syntax:** `ADD <value1> <value2> >> <destination>`

Adds two values and stores the result.

**Examples:**
```
// Add 5 to r0, store back in r0
ADD r0 5 >> r0
// Add r1 and r2, store in r3
ADD r1 r2 >> r3
// Add 10 and 20, store in x0
ADD 10 20 >> x0
```

### SUB - Subtraction

**Syntax:** `SUB <value1> <value2> >> <destination>`

Subtracts the second value from the first and stores the result.

**Examples:**
```
// Subtract 1 from r0
SUB r0 1 >> r0
// Subtract r1 from 100, store in r2
SUB 100 r1 >> r2
// Subtract x1 from x0, store in r5
SUB x0 x1 >> r5
```

## Arithmetic Operations

### MUL - Multiplication

**Syntax:** `MUL <value1> <value2> >> <destination>`

Multiplies two values and stores the result.

**Examples:**
```
// Double the value in r0
MUL r0 2 >> r0
// Multiply r1 and r2, store in r3
MUL r1 r2 >> r3
```

### DIV - Division

**Syntax:** `DIV <value1> <value2> >> <destination>`

Divides the first value by the second and stores the result.

**Examples:**
```
// Divide r0 by 2, store in r1
DIV r0 2 >> r1
// Divide 100 by r2, store in r3
DIV 100 r2 >> r3
```

### MOD - Modulo

**Syntax:** `MOD <value1> <value2> >> <destination>`

Computes the remainder of dividing the first value by the second.

**Examples:**
```
// Get remainder of r0 divided by 10
MOD r0 10 >> r1
// 17 mod 5 = 2, store in x0
MOD 17 5 >> x0
```

### SQRT - Square Root

**Syntax:** `SQRT <value> >> <destination>`

Computes the square root of a value.

**Examples:**
```
// Store 4 in r0
SQRT 16 >> r0
// Store sqrt(r1) in r2
SQRT r1 >> r2
```

### POW - Power/Exponentiation

**Syntax:** `POW <base> <exponent> >> <destination>`

Raises the base to the power of the exponent.

**Examples:**
```
// 2^3 = 8, store in r0
POW 2 3 >> r0
// r1^r2, store in r3
POW r1 r2 >> r3
```

### ABS - Absolute Value

**Syntax:** `ABS <value> >> <destination>`

Computes the absolute value.

**Examples:**
```
// Store 5 in r0
ABS -5 >> r0
// Store absolute value of r1 in r2
ABS r1 >> r2
```

### MIN - Minimum

**Syntax:** `MIN <value1> <value2> >> <destination>`

Stores the smaller of two values.

**Examples:**
```
// Store minimum of r0 and r1 in r2
MIN r0 r1 >> r2
// Store 10 in x0
MIN 10 20 >> x0
```

### MAX - Maximum

**Syntax:** `MAX <value1> <value2> >> <destination>`

Stores the larger of two values.

**Examples:**
```
// Store maximum of r0 and r1 in r2
MAX r0 r1 >> r2
// Store 20 in x0
MAX 10 20 >> x0
```

## Control Flow

### JUMP - Unconditional Jump

**Syntax:** `JUMP <label>`

Jumps to a labeled point in the code, skipping intervening instructions. The target must be a label name, not a number or register—using anything other than a label name will cause undefined behavior.

**Examples:**
```
JUMP skip_code
// This won't execute
PRINT 999
POINT skip_code
// This will execute
PRINT 111
```

### POINT - Jump Destination

**Syntax:** `POINT <label>`

Marks a location that can be jumped to with JUMP or IF. The label name is used as a reference and does nothing when executed. Only use label names as POINT identifiers—using numbers, registers, or machine memory addresses will cause undefined behavior.

**Examples:**
```
POINT loop_start
SET 5 >> r0
SUB r0 1 >> r0
// Jump back if r0 > 0
IF r0 > 0 >> loop_start
```

### IF - Conditional Jump

**Syntax:** `IF <value1> <operator> <value2> >> <label>`

Tests a condition and jumps to a label if true. Supported operators: `==`, `!=`, `<`, `>`, `<=`, `>=`. The target must be a label name, not a number or register—using anything other than a label name will cause undefined behavior.

**Examples:**
```
// Jump if r0 > 10
IF r0 > 10 >> exit_loop
// Jump if r1 equals r2
IF r1 == r2 >> equal_case
// Jump if 5 <= x0
IF 5 <= x0 >> skip
```

## Utility Operations

### NOP - No Operation

**Syntax:** `NOP`

Does nothing. Useful as a placeholder or for debugging.

```
NOP
```

### HALT - Stop Execution

**Syntax:** `HALT`

Stops the program immediately.

```
PRINT 42
HALT
// Never executes
PRINT 999
```

## Examples

### Example 1: Simple Arithmetic

```
// Set up values
SET 10 >> r0
SET 5 >> r1
// Perform operations
ADD r0 r1 >> r2
SUB r0 r1 >> r3
MUL r2 2 >> r4
// Print results
PRINT r2
PRINT r3
PRINT r4
```

### Example 2: Countdown Loop

```
// Initialize counter
SET 5 >> r0
// Mark loop start
POINT countdown
PRINT r0
SUB r0 1 >> r0
// Loop while >= 0
IF r0 >= 0 >> countdown
// Print when done
PRINT 999
```

### Example 3: Find Maximum

```
SET 42 >> r0
SET 17 >> r1
SET 89 >> r2
// Find max of r0 and r1
MAX r0 r1 >> r3
// Find max of r3 and r2
MAX r3 r2 >> r4
// Output: 89
PRINT r4
```

### Example 4: Conditional Branching

```
SET 50 >> r0
SET 50 >> r1
// Check if equal
IF r0 == r1 >> numbers_equal
// Skip if equal
PRINT 8888
JUMP skip_equal
POINT numbers_equal
// Execute if equal
PRINT 1111
POINT skip_equal
// Always execute
PRINT 9999
```

### Example 5: Calculate Factorial

```
// Calculate 5! = 120
SET 5 >> r0
SET 1 >> r1
POINT factorial_loop
IF r0 == 0 >> factorial_done
MUL r1 r0 >> r1
SUB r0 1 >> r0
JUMP factorial_loop
POINT factorial_done
PRINT r1
```

### Example 6: Memory Operations

```
// Store values in memory
SET 100 >> x0
SET 200 >> x1
// Load from memory and compute
SET x0 >> r0
SET x1 >> r1
ADD r0 r1 >> r2
PRINT r2
// Store result back in memory
SET r2 >> x2
PRINT x2
```

## Tips and Best Practices

1. **Label Names**: Always use descriptive label names with JUMP, POINT, and IF. Do not use numbers, registers, or machine memory addresses as jump targets—this causes undefined behavior.
2. **Comments**: Use `//` liberally to explain complex logic.
3. **Testing**: Test loop conditions carefully to avoid infinite loops.
4. **Memory Management**: Be mindful of how many registers and memory locations you're using.
5. **Destination Rules**: Destinations must always be registers or memory (never literals).
6. **Label Consistency**: Make sure POINT, JUMP, and IF all use the same label name for the same destination.

## Common Patterns

### Loop Pattern
```
POINT loop_name
// ... loop body ...
IF condition >> loop_name
```

### Conditional Pattern
```
IF condition >> true_branch
// false branch code
JUMP end_branch
POINT true_branch
// true branch code
POINT end_branch
```

### Function Call Simulation (using memory for storage)
```
SET arg1 >> x0        // Store argument
SET arg2 >> x1        // Store argument
// ... compute using x0, x1 ...
SET result >> x2      // Store result
```
