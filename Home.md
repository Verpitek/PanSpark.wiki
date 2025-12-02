# PanSpark Scripting Language Documentation

Welcome to the PanSpark scripting language! PanSpark is a tick-based interpreted OpCode scripting language designed for predictable performance and ease of parsing.

## Language Overview

By design, PanSpark executes only one operation per line of code, making it highly predictable and easier to understand. The syntax is strict and specific, allowing for faster parsing and higher execution speed.

### Key Features

- **Type System**: PanSpark has three internal types:
  - `Number`: JavaScript Number type (integers and floats)
  - `String`: Text strings
  - `List`: Arrays of numbers

  For script writers, the language primarily works with numbers for most operations.

- **Data Piping**: The `>>` operator means piping or moving data. For example:
  ```
  SET 10 >> num1
  ```
  This moves the value `10` to a variable named `num1`.

- **Buffer Output**: PanSpark does not print anything directly. All output is saved to a buffer that can be retrieved after the program finishes running.

## OpCode Reference

### `SET` - Variable Assignment
Allows you to set a variable from a Number or an existing variable. If only a variable name is provided, it defaults to 0.

**Syntax:**
```
SET (Number/variable) >> <variable>
SET <variable>
```

**Example:**
```
SET 10 >> num1
SET num1 >> result
SET counter        // Sets counter to 0
```

---

### `MATH` - Mathematical Operations
Performs mathematical operations on numbers or variables.

**Syntax (Binary operators):**
```
MATH (Number/variable) (operator) (Number/variable) >> (variable)
```

**Syntax (Unary operators):**
```
MATH (Number/variable) (operator) >> (variable)
```

**Available Operators:**
- **Binary operators**: `+`, `-`, `*`, `/`, `%`, `**`, `min`, `max`
- **Unary operators**: `sqrt`, `log`, `floor`, `ceil`, `sin`, `rand`, `cos`, `tan`, `abs`, `round`, `log10`, `exp`

**Examples:**
```
MATH 10 + 20 >> result
MATH num1 * num2 >> result
MATH num1 ceil >> result
MATH 16 sqrt >> result
MATH a * 2 + b / c - 3 >> result
```

---

### `PRINT` - Print Output
Prints values to the output buffer. Can handle variables, numbers, and string literals.

**Syntax:**
```
PRINT (Number/variable/"string")
```

**Examples:**
```
PRINT 10                    // Prints: 10
PRINT result               // Prints the value of 'result' variable
PRINT "Hello World!"       // Prints: Hello World!
PRINT "Computation complete" // Prints: Computation complete
```

**Note:** PRINT is the universal output command that can handle:
- Number literals: `PRINT 42`
- Variables: `PRINT myVariable`
- String literals: `PRINT "any text"`
- Lists: `PRINT myList` (displays as [1,2,3])

---

### `POINT` - Define Jump Location
Sets a named location within the code that can be jumped to.

**Syntax:**
```
POINT (name)
```

**Example:**
```
POINT loop
POINT something
```

---

### `JUMP` - Unconditional Jump
Jumps to an existing point unconditionally.

**Syntax:**
```
JUMP (name)
```

**Example:**
```
JUMP loop
JUMP something
```

**Note:** When inside a procedure (PROC), you cannot jump outside the procedure's scope.

---

### `IF` - Conditional (Jump-Style)
Conditionally jumps to a point based on a comparison. This is the legacy style using `>>` to specify a jump target.

**Syntax:**
```
IF (Number/variable) (operator) (Number/variable) >> (point)
```

**Available Operators:**
- `>` - Greater than
- `<` - Less than
- `==` - Equal to
- `!=` - Not equal to
- `>=` - Greater than or equal to
- `<=` - Less than or equal to

**Examples:**
```
IF 5 < 10 >> loop
IF num1 == num2 >> something
IF counter >= 100 >> end_loop
```

---

### `IF-ELSE-ELSEIF-ENDIF` - Block-Style Conditionals
Block-style conditionals provide a cleaner syntax for multi-branch logic without requiring manual jump points.

**Syntax:**
```
IF (condition)
  // code if true
ELSEIF (condition)
  // code if this condition is true
ELSE
  // code if all conditions false
ENDIF
```

**Examples:**

Basic IF-ELSE:
```panspark
SET 10 >> x
IF x > 5
  PRINT "greater"
ELSE
  PRINT "lesser"
ENDIF
```

Multiple conditions with ELSEIF:
```panspark
SET 35 >> age
IF age < 13
  PRINT "child"
ELSEIF age < 20
  PRINT "teen"
ELSEIF age < 60
  PRINT "adult"
ELSE
  PRINT "senior"
ENDIF
```

IF without ELSE:
```panspark
SET 10 >> x
IF x > 5
  PRINT "yes"
ENDIF
PRINT "done"  // Always prints
```

With logical operators:
```panspark
SET 15 >> x
SET 25 >> y
IF x > 10 AND y > 20
  PRINT "both conditions met"
ELSE
  PRINT "at least one condition failed"
ENDIF
```

---

### `END` - End Program
Terminates the program execution.

**Syntax:**
```
END
```

**Example:**
```
END
```

---

### `FOR` - Define a FOR loop
Defines a for loop with an iteration variable, start value, end value, and optional step.

**Syntax:**
```
FOR (iterator) (start) (end) [step]
ENDFOR
```

**Parameters:**
- `iterator` - Variable name for the loop counter
- `start` - Starting value (inclusive)
- `end` - Ending value (inclusive)
- `step` - Optional increment/decrement value (default: 1)

**Important Notes:**
- FOR loops can be nested but may impact performance
- Step can be negative for reverse loops
- CONTINUE respects the step value

**Examples:**

Basic loop (step = 1):
```panspark
FOR i 0 5
  PRINT i  // 0, 1, 2, 3, 4, 5
ENDFOR
```

Loop with custom step:
```panspark
FOR i 0 10 2
  PRINT i  // 0, 2, 4, 6, 8, 10
ENDFOR
```

Reverse loop:
```panspark
FOR i 10 0 -1
  PRINT i  // 10, 9, 8, ... 0
ENDFOR
```

Reverse with step -2:
```panspark
FOR i 10 0 -2
  PRINT i  // 10, 8, 6, 4, 2, 0
ENDFOR
```

---

### `BREAK` - Breaks out of a FOR loop

**Syntax:**
```
BREAK
```

**Example:**
```
FOR i num1 num2
  PRINT i
  BREAK
ENDFOR
```

---

### `CONTINUE` -  Continues a FOR loop

**Syntax:**
```
CONTINUE
```

**Example:**
```
FOR i 0 5
  IF i == 2 JUMP skip
  PRINT i
  JUMP next
  POINT skip
  CONTINUE
  POINT next
ENDFOR
```

---

### `PROC` - Define Procedure
Defines a procedure (function) with isolated memory scope. Procedures can accept parameters and return values.

**Syntax:**
```
PROC (name) ((variables separated by ,))
  // procedure body
ENDPROC
```

**Important Notes:**
- The name must be separated from the argument parentheses
- Procedures have their own isolated memory layer
- Cannot jump outside of a procedure's scope
- Arguments defined in the procedure can be used within it

**Example:**
```
PROC add (a, b)
  MATH a + b >> result
  RETURN result
ENDPROC

PROC square (x)
  MATH x * x >> squared
  RETURN squared
ENDPROC
```

---

### `RETURN` - Return from Procedure
Returns a value from a procedure. If no value is specified, returns 0.

**Syntax:**
```
RETURN (Number/variable)
RETURN
```

**Example:**
```
PROC add (a, b)
  MATH a + b >> result
  RETURN result
ENDPROC

PROC doSomething ()
  PRINT "Done"
  RETURN
ENDPROC
```

---

### `CALL` - Call Procedure
Calls a defined procedure with arguments and optionally stores the return value.

**Syntax:**
```
CALL (PROC name) ((arguments)) >> (variable)
CALL (PROC name) ((arguments))
```

**Example:**
```
CALL add (1, 3) >> result
CALL square (5) >> squared_value
PRINT result
```

---

### `WAIT` - Wait for Ticks
Pauses execution for a specified number of ticks.

**Syntax:**
```
WAIT (Number/variable)
```

**Example:**
```
WAIT 100
WAIT delay_time
```

---

### `INC` - Increment
Increments a variable by 1.

**Syntax:**
```
INC (variable)
```

**Example:**
```
SET 0 >> counter
INC counter
PRINT counter  // outputs: 1
```

---

### `DEC` - Decrement
Decreases a variable by 1.

**Syntax:**
```
DEC (variable)
```

**Example:**
```
SET 10 >> counter
DEC counter
PRINT counter  // outputs: 9
```

---

### `FREE` - Free Memory
Frees a variable from memory, removing it completely.

**Syntax:**
```
FREE (variable)
```

**Example:**
```
SET 100 >> temp
PRINT temp
FREE temp
```

---

### `NOP` - No Operation
No operation instruction. Does nothing. Useful as a placeholder or for timing.

**Syntax:**
```
NOP
```

**Example:**
```
NOP
```

---

### `MEMDUMP` - Memory Dump
Dumps all available variable memory to the output buffer. Shows both global memory and procedure-local memory (if inside a procedure).

**Syntax:**
```
MEMDUMP
```

**Example:**
```
SET 10 >> x
SET 20 >> y
MEMDUMP
```

**Output Format:**
```
DUMPING MEMORY at line X
  [GLOBAL MEMORY]
    x: 10
    y: 20
END OF MEMORY DUMP
```

---

### `TICK` - Get Current Tick
Saves the current execution tick/instruction counter to a variable.

**Syntax:**
```
TICK (variable)
```

**Example:**
```
TICK current_tick
PRINT current_tick
```

---

### `IMPORT` - Import Module
Imports a module containing custom OpCodes. Modules must be loaded programmatically before the script runs.

**Syntax:**
```
IMPORT "(module_name)"
```

**Example:**
```
IMPORT "list"
IMPORT "custom_module"
```

---

## List Operations

PanSpark provides built-in operations for working with lists of numbers.

### `LIST_CREATE` - Create List
Creates a new empty list variable.

**Syntax:**
```
LIST_CREATE (list_name)
```

**Example:**
```
LIST_CREATE list1
LIST_CREATE myNumbers
```

---

### `LIST_PUSH` - Add Element
Adds a number to the end of a list.

**Syntax:**
```
LIST_PUSH (Number/variable) >> (list_name)
```

**Example:**
```
LIST_CREATE list1
LIST_PUSH 10 >> list1
LIST_PUSH 20 >> list1
LIST_PUSH num1 >> list1
```

---

### `LIST_SET` - Set Element
Sets a value at a specific index in the list.

**Syntax:**
```
LIST_SET (Number/variable) (index) >> (list_name)
```

**Example:**
```
LIST_CREATE list1
LIST_PUSH 10 >> list1
LIST_PUSH 20 >> list1
LIST_SET 999 0 >> list1  // Sets first element to 999
```

---

### `LIST_GET` - Get Element
Gets a value from a specific index in the list and stores it in a variable.

**Syntax:**
```
LIST_GET (list_name) (index) >> (variable)
```

**Example:**
```
LIST_CREATE list1
LIST_PUSH 10 >> list1
LIST_PUSH 20 >> list1
LIST_GET list1 0 >> first_element
PRINT first_element  // outputs: 10
```

---

### `LIST_SORT` - Sort List
Sorts the list in ascending or descending order.

**Syntax:**
```
LIST_SORT (list_name) (min/max)
```

**Parameters:**
- `min` - Sorts from lowest to highest (ascending)
- `max` - Sorts from highest to lowest (descending)

**Example:**
```
LIST_CREATE list1
LIST_PUSH 50 >> list1
LIST_PUSH 10 >> list1
LIST_PUSH 30 >> list1
LIST_SORT list1 min  // Sorts: [10, 30, 50]
LIST_SORT list1 max  // Sorts: [50, 30, 10]
```

---

## Comments

Lines starting with `//` are treated as comments and are ignored during execution.

**Example:**
```
// This is a comment
SET 10 >> num1  // This sets num1 to 10
```

---

## Creating Custom OpCodes

You can extend PanSpark by creating custom OpCodes. Here's how:

### Module Structure

Create a module file (e.g., `mymodule.ts`) with a `registerWith` function:

```typescript
import { PanSparkVM, OpCodeHandler, InterpreterContext } from './vm';

export function registerWith(vm: PanSparkVM): void {
  vm.registerOpCode("MY_OPCODE", (args, context) => {
    // Your implementation here
    // args: string[] - The arguments passed to your opcode
    // context: InterpreterContext - Access to the interpreter
  });
}
```

### InterpreterContext Interface

The context object provides access to:

```typescript
export interface InterpreterContext {
  buffer: string[];                        // Output buffer
  variableMemory: Map<string, Variable>;   // Global variable memory
  procVariableMemory: Map<string, Variable>; // Procedure-local memory
  procLock: boolean;                       // True if inside a procedure
  getVar: (name: string, line: number) => Variable;  // Get a variable safely
  setVar: (name: string, value: Variable) => void;   // Set a variable
}
```

### Variable Types

Variables use a discriminated union type with three possible types:

```typescript
type Variable =
  | { type: PanSparkType.Number; value: number }
  | { type: PanSparkType.String; value: string }
  | { type: PanSparkType.List; value: number[] };
```

Helper functions for creating variables:
```typescript
const Num = (value: number): Variable => ({ type: PanSparkType.Number, value });
const Str = (value: string): Variable => ({ type: PanSparkType.String, value });
const List = (value: number[]): Variable => ({ type: PanSparkType.List, value });
```

### Example: Custom OpCode

```typescript
export function registerWith(vm: PanSparkVM): void {
  vm.registerOpCode("DOUBLE", (args, context) => {
    // DOUBLE varName >> result
    const inputVar = context.getVar(args[0], 0);

    if (inputVar.type === PanSparkType.Number) {
      const doubled = Num(inputVar.value * 2);
      context.setVar(args[2], doubled);
    } else {
      throw new Error("DOUBLE requires a numeric variable");
    }
  });
}
```

Usage in PanSpark:
```
IMPORT "mymodule"
SET 5 >> x
DOUBLE x >> result
PRINT result  // outputs: 10
```

---

## Running PanSpark

### Basic Usage

```typescript
import { PanSparkVM } from "./panspark";

const vm1 = new PanSparkVM();

let code: string = `
SET 10 >> num1
SET 20 >> num2
SET result
MATH num1 + num2 >> result
PRINT result`;

const program1 = vm1.run(vm1.compile(code));

while (program1.next().done === false) {
}

for (let line of vm1.buffer) {
  console.log(line);
}

vm1.resetVM();
```

---

## Performance Optimizations

The PanSpark VM includes several optimizations:

- **Pre-compiled instructions**: Jump targets and custom handlers are cached during compilation
- **Inline math operations**: Common operators are inlined for faster execution
- **Object pooling**: Stack frames for procedure calls are reused
- **Batch execution**: Sequential non-blocking instructions can be processed together

These optimizations are transparent to script writers but provide significant performance benefits.

---

## Error Handling

PanSpark provides detailed error messages including:
- Line numbers where errors occurred
- Description of what went wrong
- Suggestions for fixing common issues

Common errors:
- **Undefined variable**: Variable not set before use
- **Undefined jump point**: JUMP/IF referencing non-existent POINT
- **Out of scope jump**: Attempting to JUMP outside procedure boundaries
- **Type mismatch**: Using string/list where number expected
- **Invalid syntax**: Malformed OpCode usage

---

## Best Practices

1. **Initialize variables**: Always use `SET` before using a variable (or use `SET varname` to default to 0)
2. **Free unused variables**: Use `FREE` to clean up memory when variables are no longer needed
3. **Use procedures**: Break complex logic into reusable procedures
4. **Comment your code**: Use `//` to explain complex sections
5. **Check bounds**: When using list operations, validate indices
6. **Handle errors**: Use conditional checks before operations that might fail

---

## Example Programs

### Simple Counter
```
SET counter  // Defaults to 0
POINT loop
  PRINT counter
  INC counter
  IF counter < 10 >> loop
END
```

### Factorial Calculator
```
PROC factorial (n) {
  IF n <= 1 >> base_case
  MATH n - 1 >> n_minus_1
  CALL factorial (n_minus_1) >> result
  MATH n * result >> final
  RETURN final

  POINT base_case
  RETURN 1
}

SET 5 >> input
CALL factorial (input) >> result
PRINT result  // outputs: 120
```

### Fibonacci Sequence
```
SET 0 >> a
SET 1 >> b
SET counter  // Defaults to 0

POINT loop
  PRINT a
  MATH a + b >> temp
  SET b >> a
  SET temp >> b
  INC counter
  IF counter < 10 >> loop
END
```

### Nested for loop example
```
FOR i 0 3
  FOR j 0 3
    IF j == 2 JUMP inner_break
    PRINT "Inner loop"
    JUMP inner_next
    POINT inner_break
    BREAK
    POINT inner_next
  ENDFOR
  PRINT "Outer loop"
ENDFOR
```

### List Operations Example
```
// Create and populate a list
LIST_CREATE numbers
LIST_PUSH 50 >> numbers
LIST_PUSH 10 >> numbers
LIST_PUSH 30 >> numbers
LIST_PUSH 40 >> numbers
LIST_PUSH 20 >> numbers

// Get and print first element
LIST_GET numbers 0 >> first
PRINT "First element:"
PRINT first

// Sort ascending
LIST_SORT numbers min
PRINT "Sorted (ascending):"
PRINT numbers

// Sort descending
LIST_SORT numbers max
PRINT "Sorted (descending):"
PRINT numbers

// Modify an element
LIST_SET 999 2 >> numbers
PRINT "After setting index 2 to 999:"
PRINT numbers
```

---

## Type Introspection

### `TYPEOF` - Check Variable Type

Gets the type of a variable at runtime. Returns one of: `number`, `string`, `list`, or `undefined`.

**Syntax:**
```
TYPEOF <variable> >> <result>
```

**Example:**
```panspark
SET 42 >> num
SET "hello" >> str
LIST_CREATE mylist

TYPEOF num >> type1
TYPEOF str >> type2
TYPEOF mylist >> type3
TYPEOF undefined_var >> type4

PRINT type1  // outputs: number
PRINT type2  // outputs: string
PRINT type3  // outputs: list
PRINT type4  // outputs: undefined
```

---

## String Functions

#### `STR_UPPER` - Convert to Uppercase

**Syntax:**
```
STR_UPPER <string> >> <result>
```

**Example:**
```panspark
SET hello >> str
STR_UPPER str >> upper
PRINT upper  // outputs: HELLO
```

#### `STR_LOWER` - Convert to Lowercase

**Syntax:**
```
STR_LOWER <string> >> <result>
```

**Example:**
```panspark
SET WORLD >> str
STR_LOWER str >> lower
PRINT lower  // outputs: world
```

#### `STR_TRIM` - Remove Whitespace

**Syntax:**
```
STR_TRIM <string> >> <result>
```

**Example:**
```panspark
SET "  hello  " >> str
STR_TRIM str >> trimmed
PRINT trimmed  // outputs: hello
```

#### `STR_REPLACE` - Find and Replace Text

**Syntax:**
```
STR_REPLACE <string> <find> <replace> >> <result>
```

**Example:**
```panspark
SET "hello world" >> str
STR_REPLACE str "world" "universe" >> replaced
PRINT replaced  // outputs: hello universe
```

#### `STR_CONTAINS` - Check for Substring

Returns 1 if found, 0 if not found.

**Syntax:**
```
STR_CONTAINS <string> <substring> >> <result>
```

**Example:**
```panspark
SET "hello world" >> str
STR_CONTAINS str "world" >> found
PRINT found  // outputs: 1

STR_CONTAINS str "xyz" >> found2
PRINT found2  // outputs: 0
```

#### `STR_CHAR` - Get Character at Index

**Syntax:**
```
STR_CHAR <string> <index> >> <result>
```

**Example:**
```panspark
SET "hello" >> str
STR_CHAR str 1 >> char
PRINT char  // outputs: e
```

---

## Advanced List Operations

#### `LIST_LENGTH` - Get List Size

**Syntax:**
```
LIST_LENGTH <list> >> <result>
```

**Example:**
```panspark
LIST_CREATE mylist
LIST_PUSH 10 >> mylist
LIST_PUSH 20 >> mylist
LIST_PUSH 30 >> mylist
LIST_LENGTH mylist >> len
PRINT len  // outputs: 3
```

#### `LIST_REVERSE` - Reverse a List

**Syntax:**
```
LIST_REVERSE <list> >> <result>
```

**Example:**
```panspark
LIST_CREATE mylist
LIST_PUSH 1 >> mylist
LIST_PUSH 2 >> mylist
LIST_PUSH 3 >> mylist
LIST_REVERSE mylist >> reversed
LIST_GET reversed 0 >> first
PRINT first  // outputs: 3
```

#### `LIST_FIND` / `LIST_INDEX_OF` - Find Element

Returns the index of the element, or -1 if not found.

**Syntax:**
```
LIST_FIND <list> <value> >> <result>
LIST_INDEX_OF <list> <value> >> <result>
```

**Example:**
```panspark
LIST_CREATE mylist
LIST_PUSH 10 >> mylist
LIST_PUSH 20 >> mylist
LIST_PUSH 30 >> mylist
LIST_FIND mylist 20 >> index
PRINT index  // outputs: 1

LIST_FIND mylist 99 >> notfound
PRINT notfound  // outputs: -1
```

#### `LIST_CONTAINS` - Check if Contains Value

Returns 1 if found, 0 if not.

**Syntax:**
```
LIST_CONTAINS <list> <value> >> <result>
```

**Example:**
```panspark
LIST_CREATE mylist
LIST_PUSH 10 >> mylist
LIST_PUSH 20 >> mylist
LIST_CONTAINS mylist 20 >> found
PRINT found  // outputs: 1
```

#### `LIST_REMOVE` - Remove Element from List

Removes element at index and returns the removed value.

**Syntax:**
```
LIST_REMOVE <list> <index> >> <result>
```

**Example:**
```panspark
LIST_CREATE mylist
LIST_PUSH 10 >> mylist
LIST_PUSH 20 >> mylist
LIST_PUSH 30 >> mylist
LIST_REMOVE mylist 1 >> removed
PRINT removed  // outputs: 20
LIST_LENGTH mylist >> len
PRINT len  // outputs: 2
```

---

## Logical Operators in Conditionals

Use `AND`, `OR`, and `NOT` for complex conditions:

#### AND Operator

**Syntax:**
```
IF <expr1> <op1> <expr2> AND <expr3> <op2> <expr4> >> <label>
```

**Example:**
```panspark
SET 10 >> x
SET 20 >> y
IF x < 15 AND y > 10 >> success
PRINT "At least one condition failed"
JUMP end
POINT success
PRINT "Both conditions are true"
POINT end
```

#### OR Operator

**Syntax:**
```
IF <expr1> <op1> <expr2> OR <expr3> <op2> <expr4> >> <label>
```

**Example:**
```panspark
SET 10 >> x
SET 5 >> y
IF x > 20 OR y < 10 >> either_true
PRINT "Both conditions failed"
JUMP end
POINT either_true
PRINT "At least one condition is true"
POINT end
```

#### NOT Operator

**Syntax:**
```
IF NOT <variable> >> <label>
```

**Example:**
```panspark
SET 0 >> x
IF NOT x >> x_is_zero
PRINT "X is not zero"
JUMP end
POINT x_is_zero
PRINT "X is zero"
POINT end
```

---

## Error Handling with TRY-CATCH

PanSpark includes error handling. When an error is caught, it's output to the buffer and stored in the error variable.

**Syntax:**
```
TRY <error_variable>
  // Code that might fail
CATCH
  // Handle the error
ENDTRY
```

**Example - Catching Errors:**
```panspark
TRY error
  MATH 10 / 0 >> result  // This will throw!
  PRINT "This won't execute"
CATCH
  PRINT error  // outputs: Division by zero error: cannot divide 10 by 0
ENDTRY
```

**Manual Error Throwing:**
```panspark
TRY err
  THROW "Something went wrong!"
CATCH
  PRINT err  // outputs: Something went wrong!
ENDTRY
```

**Catching Undefined Variables:**
```panspark
TRY err
  PRINT undefined_variable
CATCH
  PRINT "Caught undefined variable error"
ENDTRY
```

**Nested Try Blocks:**
```panspark
TRY outer_err
  TRY inner_err
    THROW "Inner error"
  CATCH
    PRINT "Inner catch"
  ENDTRY
  PRINT "After inner try"
CATCH
  PRINT "Outer catch"
ENDTRY
```

---

## QR Code Compression

Encode PanSpark programs to QR-friendly base64 format for compact code distribution and sharing.

> **Important:** PanSpark requires newlines to separate statements. Code must be properly formatted with each instruction on its own line.

### `encodeForQR()` - Encode Program to QR Format

**Usage (TypeScript):**
```typescript
const vm = new PanSparkVM();
const code = `SET 10 >> x
SET 20 >> y
MATH x + y >> sum
PRINT sum`;
const encoded = vm.encodeForQR(code);
// Returns base64-encoded string suitable for QR code generation
```

**Features:**
- Removes comments and normalizes whitespace
- Abbreviates opcodes for maximum compression
- Base64 encodes the result
- Preserves statement semantics
- Input code must have proper newline separation

### `decodeFromQR()` - Decode QR Data Back to Code

**Usage (TypeScript):**
```typescript
const decoded = vm.decodeFromQR(encoded);
// Returns executable PanSpark code
```

### `decodeQRToInstructions()` - Decode and Compile in One Step

**Usage (TypeScript):**
```typescript
const instructions = vm.decodeQRToInstructions(encoded);
const program = vm.run(instructions);
```

### Compression Example

```typescript
const vm = new PanSparkVM();
const code = `
SET 10 >> x
SET 20 >> y
MATH x + y >> sum
PRINT sum
`;

// Encode for QR
const encoded = vm.encodeForQR(code);
console.log("Encoded:", encoded);

// Decode and execute
const decoded = vm.decodeFromQR(encoded);
const instructions = vm.compile(decoded);
const program = vm.run(instructions);
while (program.next().done === false) {}
console.log("Output:", vm.buffer);
```

---

## State Persistence

The `saveState()` and `loadState()` functions allow you to save and resume program execution with all state preserved, including error handling state:

```typescript
const vm = new PanSparkVM();
const code = `...`;
const instructions = vm.compile(code);
const program = vm.run(instructions);

// Run partial execution
for (let i = 0; i < 10; i++) {
  program.next();
}

// Save state (including TRY-CATCH state)
const savedState = vm.saveState(instructions);

// Load state in a new VM
const vm2 = new PanSparkVM();
const restoredInstructions = vm2.loadState(savedState);
const program2 = vm2.run(restoredInstructions);

// Continue execution
while (program2.next().done === false) {}
```
