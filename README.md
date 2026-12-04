# csa-lab4

[Russian version / Русская версия](./README-ru.md)

Yaroslav Makogon, P3218

`lisp | cisc | harv | mc | tick | binary | stream | port | cstr | prob2 | cache`

---

## Programming language

The language is a Lisp dialect based on S-expressions. A program is a sequence of forms.
Each form is either an atom or a list of the form `(operator arguments...)`.

### Syntax (BNF)

```bnf
<program>   ::= <expr-list>
<expr>      ::= <atom> | <list>
<atom>      ::= <number> | <symbol> | <string>
<list>      ::= "(" <expr-list> ")"
<expr-list> ::= eps | <expr> <expr-list>

<number>    ::= ["-"] <digit> {<digit>}
<symbol>    ::= <letter> {<letter> | <digit> | "-" | "_"}
<string>    ::= '"' {<char>} '"'        ; <char> is any character except '"'
```

A list `(f a b ...)` represents the application of `f` to its arguments.
Special forms (`if`, `while`, `setq`, `defun`, `progn`, etc.) are lists whose first
element is a reserved symbol. The code generator distinguishes special forms from
ordinary applications.

### Semantics

**Evaluation strategy.** Evaluation is applicative (eager). Arguments are evaluated
from left to right before the operation is applied. Special forms with lazy behavior
are exceptions. An `if` evaluates only the selected branch, and a `while` evaluates
its body only while the condition holds. The compiler implements this behavior using
jumps. The generated program contains both branches of an `if`, but the jumps ensure
that only the selected branch runs.

**Scope.** Global variables (`setq`) occupy fixed addresses in static data memory.
Function parameters reside on the stack and are accessed relative to the frame
pointer register, FP. Each call gets its own stack frame, so recursion works
correctly. Functions have no local variables.

**Typing.** The language is dynamically typed. Its only value type is a 32-bit
machine word. True is `0x1` and false is `0x0`. A string value is a pointer
(the address of a null-terminated C string, or cstr, in data memory).

**Literals**

- A numeric literal (`42`) uses immediate addressing (`mov.l #42, D0`).
- A string literal (`"Hi"`) resides in static data memory as a cstr. Each character
  occupies one machine word, and a zero word terminates the string. The generated
  code uses the address of the string.

### Supported constructs

| Form | Purpose |
|------|---------|
| `setq` | Assign a value to a global variable using `(setq x (expr))`. |
| `if` | Branch using `(if cond expr1 expr2)`, where `cond` returns 1 or 0. |
| `while` | Loop using `(while cond body...)`, where `cond` returns 1 or 0. |
| `progn` | Evaluate a sequence of expressions and return the value of the last one. |
| `defun` | Define a function with `(defun f (a b ...) body...)` and call it with `(f 1 x)`. |
| `read` | Read one word (4 bytes) from the input, as in `(setq x (read))`. |
| `print` | Output the value of an expression as a word using `(print (expr))`. |
| `prints` | Output a string literal using `(prints "Hi")`. |
| `alloc` | Allocate an array. For example, `(alloc arr 100)` allocates 100 elements under the name `arr`. |
| `lget` | Read an element using `(lget arr i)`. |
| `lset` | Write an element using `(lset arr i val)`. |

The binary operators are `+ - * / and or`. The invocation syntax is `([op] a b)`.

The comparison operators `= != <` return 1 or 0.

---

## Memory organization

**Machine word.** A word is 32 bits wide. Memory is byte-addressable (one byte per
cell), and words use big-endian byte order. The processor uses a Harvard architecture
with separate instruction memory (IM) and data memory (DM).

**Registers.** D0–D3 are data registers, A0–A3 are address registers, SP is the stack
pointer, FP is the frame pointer, PC is the program counter, and PS holds the NZVC
flags. All registers are 32 bits wide except PS, which is 4 bits wide.

**Addressing modes.** The processor supports register `Dx`, immediate `#imm`,
indirect `(Ax)`, displacement `d(Ax)`, indexed `d(Ax,Yx)`, predecrement `-(Ax)`,
and postincrement `(Ax)+` addressing.

**Memory layout**

- **Literals.** Numeric literals appear in the code as immediate operands. String
  literals occupy consecutive locations in static DM starting at `0x1000`. Each
  character occupies one word (4 bytes), and a zero word terminates each string.
- **Constants.** Constants have no separate storage. Instructions encode numeric
  literals directly.
- **Variables.** Global variables occupy one word each in static DM, starting at
  address 0 and advancing in 4-byte steps. Function parameters reside on the stack
  and use `d(FP)` addressing.
- **Arrays.** The `alloc` form reserves space in static DM starting at `0x2000`.
- **Instructions.** The assembler places instructions consecutively in IM.
  Instruction lengths range from 2 to 7 bytes.
- **Procedures.** The compiler inserts each function into the instruction stream
  and places a `jmp` before its body. Sequential execution skips the body, which
  runs only when invoked by `call`. The calling sequence pushes the arguments
  onto the stack, executes `call`, and cleans up the stack. The `call` and `ret`
  instructions save and restore FP and the return address.

**Memory latency.** Both IM and DM have a response time of 5 clock cycles.
The microcode contains wait loops in which the control unit (CU) checks whether
memory is ready for a read or write using the `not_im_rdy` and `not_dm_rdy`
branches. The CU stays in the loop until memory is ready.

---

## Instruction set

**Data types.** The processor operates on 32-bit words in byte-addressable,
big-endian memory.

**Long and byte modes.** As in Wrench, some instructions support two operand sizes,
`.l` (long, 4 bytes) and `.b` (byte, 1 byte). The `lb` bit in the opcode selects
the mode. In byte mode, the operation affects only the least significant byte.
Address register predecrement and postincrement use a step of 1 in byte mode
and 4 in long mode.

**Input and output.** The processor uses port-mapped I/O with dedicated `in` and
`out` instructions. Three numbered ports are available for input and output.
Each transfer carries one machine word (4 bytes). Input is a stream of words
(tokens). A port takes 5 cycles to become ready. The processor handles this delay
in the same way as IM and DM latency.

**Control flow.** The ISA provides absolute jumps and calls (`jmp`, `call`, with a
4-byte address), conditional branches (`beq/bne/bmi/bpl/bvs/bcs/bcc`, with a
2-byte PC-relative displacement), and `ret`.

**Cycles per instruction.** The cycle count varies considerably with the
microinstruction type, operand addressing modes, and configured I/O, DM, and IM
latencies. With a memory access latency of 5 cycles, instructions take roughly
20–40 cycles on average. This is fairly inefficient, but improving performance
would require substantial work. Possible approaches include an instruction
prefetch queue like the one in the Intel 8086, microcode optimization, a cache,
or a pipeline.

For more information about the ISA, see [docs/isa.md](./docs/isa.md).

### Instruction encoding

The opcode is 16 bits wide.

```text
[lb:1][instr:4][instr_type:3][arg1_type:3][arg2_type:3][is_addr_dest:1][rsv:1]
```

- `lb` specifies the operand size. A value of 1 selects a word (4 bytes), and 0 selects a byte.
- `instr_type` specifies the instruction class. The encodings are `000` for system,
  `001` for ALU, `010` for control flow, and `011` for I/O.
- `arg*_type` specifies the operand addressing mode (`none/ind/disp/idx/imm/reg/pre/post`).
- `is_addr_dest` indicates that the destination is a memory location.

Operand bytes follow the opcode. A register occupies 1 byte, with its number in
the low 4 bits. An immediate operand occupies 4 bytes, and a displacement occupies
2 bytes. A complete instruction occupies 2–7 bytes. The assembler always encodes
`call` and `ret` with `lb=1`, so the stack advances in 4-byte steps.

---

## Translator

I implemented two translators, one from Lisp to assembly and one from assembly
to bytes. Translating even this limited dialect of Lisp directly into machine code
for this ISA turned out to be very difficult. Debugging it was even harder.
I therefore split translation into two stages. Lisp first compiles to assembly,
and the assembler then emits bytes. This puts address resolution and mnemonic
encoding in `asm.translator`, leaving `lisp.translator` mainly responsible for
mapping the semantics of Lisp expressions to ISA instructions.

```mermaid
flowchart TD
    L["code.lisp"] --> LT["lisp.translator · generate_asm"]
    LT -->|ASM| AT["asm.translator · assemble"]
    A["code.asm"] --> AT
    AT -->|Bytes| B["binio"]
    LT -->|Initial data| B
    AT --> H["code_hex · listing"]
    AT --> D["disasm_map"]
    B --> IM["out.im.bin"]
    B --> DM["out.dm.bin"]
    IM --> M["model.py · DataPath and microcoded ControlUnit"]
    DM --> M
    I["io.in"] --> M
    D -->|Mnemonics| M
    M --> J["journal.log"]
    M --> O["Port output"]
```

**Overall flow.** There are two entry modes. When starting `main`, select `lisp`
or `asm` via standard input. The input files are `code.lisp` (or `code.asm` in
assembly mode) for the source code and `io.in` for the I/O input buffers.
In `lisp` mode, the translator first generates assembly and produces the binary
data image `out.dm.bin`. The assembler then produces `out.im.bin`. Once translation
is complete, the processor model takes `out.im.bin`, `out.dm.bin`, and `io.in`
as inputs. It produces I/O output and the execution log `journal.log`.

### Lisp to assembly (`translator/lisp/translator.py`)

The code generator maintains one invariant. The value of every expression ends up
in `D0`.

Nested expressions use the stack. For a binary operation `(op a b)`, the generated
code evaluates the right operand first and pushes it onto the stack. It then
evaluates the left operand, leaving the result in D0, pops the right operand into
D1, and performs the operation. This order ensures that noncommutative operations
such as `-` and `/` compute `D0 = a op b` with the operands in the correct order.

For example, `(+ 2 3)` compiles to the following instructions.

```asm
mov.l #3, D0
mov.l D0, -(SP)
mov.l #2, D0
mov.l (SP)+, D1
add.l D1, D0
```

**Arrays.** The `alloc` form reserves a region in DM (starting at `0x2000`) and
records the address of the first element. To access an element, the generated
code computes `base + i*4` using `mul` to multiply the index by 4. It then reads
from or writes to the resulting address.

```lisp
(lget arr i)    ; -> D0 = memory[base + i*4]
(lset arr i v)  ; memory[base + i*4] = v
```

**Recursion.** The compiler places a jump (`jmp`) before each function defined
with `defun` so that sequential execution skips the function body.

```asm
jmp over
fun:
   ; body
   ret
over:
```

Function parameters reside on the stack and are addressed relative to FP.
Each `call` saves the old FP and the return address on the stack, then creates a
new frame. Recursive calls can therefore use their own parameters without
overwriting those of other calls. For a function with `n` arguments, parameter
`i` (counting from 0 on the left) is at offset `(n-i)*4` from FP. After the
function returns, the return sequence removes the arguments from the stack
with `add #n*4, SP`.

### Assembly to bytes (`translator/asm/translator.py`)

The assembler makes two passes. The first computes the addresses of all labels
using `instr_size` to determine each instruction's length. The second emits bytes,
substituting the computed addresses into jump instructions.

In addition to `assemble`, the translator provides two functions.

- `code_hex(text)` produces a debugging listing in the format `<addr> - <HEXCODE> - <mnemonic>`.
- `disasm_map(text)` returns an `{address: mnemonic}` mapping that the model uses
  to print instruction mnemonics in the execution log.

**Binary file format (`binio.py`).** The `write_im` and `write_dm` functions save
IM and DM in separate binary files.

- `out.im.bin` contains the program bytes in the order in which they appear in IM.
- `out.dm.bin` contains the data memory image, including every byte from address 0
  through the highest occupied address. Strings start at `0x1000` and arrays at
  `0x2000`.

---

## Processor model

This part of the lab took the most time. I split the DataPath into two blocks,
the execution unit (EU) and the bus interface unit (BIU), which handles memory
access.

![DataPath: Execution Unit](./docs/EU.svg)

![DataPath: Bus Interface Unit](./docs/BIU.svg)

For readability, the diagrams omit almost all control signals. Each register
has its own latch signal, and each multiplexer has a set of signals that select
the bus from which it forwards data.

The diagrams are largely self-explanatory, but a few design decisions deserve
some additional detail.

1. **Auxiliary ALU registers.** I added `alu_res`, `op1`, and `op2` to simplify
   the microcode. They let me extract sequences shared by the microprograms for
   different instructions and addressing modes into subroutines, reducing the
   overall size of the microcode.
2. **PC update logic (adder and mux5).** PC points to the next byte to be read
   from instruction memory. Instruction fields are aligned and fetched in
   units of 1, 2, or 4 bytes. The amount added to PC depends on the field being
   fetched. The circuit supports the following cases.

   - `sum_shrt` with a constant of 1, 2, or 4 advances PC during sequential execution.
   - `m5_br` with `sum_load` passes the bus value through without addition for
     an unconditional `jmp`.
   - `m5_br` with `sum_shrt` uses the low two bytes as a signed displacement
     for conditional branches.
   - `m5_dr` with `sum_load` restores PC from memory when returning from a subroutine.

3. **Address calculation.** For complex addressing modes, the ALU computes the
   effective address and places it in AR. I considered a separate address
   generation unit (AGU), but decided the extra hardware was unnecessary.
   Only predecrement and postincrement addressing would benefit.

### Control unit

![Control Unit](./docs/CU.svg)

The model simulates a microprogrammed processor one clock cycle at a time.
It executes microcode stored in a separate binary file, `microcode-res.bin`.
On each cycle, the CU produces a set of control signals for the DataPath.

Microcode memory stores fixed-length 84-bit microinstructions at 9-bit addresses.
The microprogram counter, µPC, points to the next microinstruction to execute.

There are two types of microinstructions.

- **Simple** microinstructions specify a set of control signals and substitutions.
  A 4-bit register, `reg`, latches the register number from the instruction.
  The microcode can substitute the value of `reg` for explicit mux1/mux2 select
  signals or register latch signals. This lets a single microprogram operate on
  any register.
- **Branch** microinstructions control execution within the microcode. They can
  branch when part of IR or the NZVC flags match a pattern, or when I/O, DM,
  or IM is not ready (`not_im_rdy`, etc.). They can also jump unconditionally
  to a 9-bit address or use ja1/ja2 to support microcode subroutines nested up
  to two levels deep.

See [docs/control-unit.md](./docs/control-unit.md) for more information about the
CU and the microcode layout.

The microcode source is available in [microcode.txt](./processor_model/control_unit/microcode/microcode.txt).

**Inputs.** Binary machine code (IM), data (DM), and the input file (`io.in`).

**Outputs.** Data from the output ports and a log of processor states.

**Execution log (`journal.log`).** Each trace line represents one clock cycle
and records the control signals and register states. On an instruction fetch,
the line also includes the instruction mnemonic. The log begins with the state
of the input ports and ends with the contents of the output ports in both
hexadecimal and string form.

---

## Testing

Golden tests compare the disassembly listing and simulator output against
their expected values.

The implemented programs and algorithms include `hello`, `cat`, `hello_user_name`,
`sort`, double-precision arithmetic, and `prob2`. The last program solves
[Project Euler Problem 2](https://projecteuler.net/problem=2) by finding the sum
of the even Fibonacci terms whose values do not exceed four million.

The test files are in [golden](./golden).
