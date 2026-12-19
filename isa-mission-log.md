# ISA Design Project Mission Log

**Student Name:** [Your Name]
**GitHub Username:** [your-username]
**Repository:** https://github.com/your-username/comp-org
**Semester:** [Semester/Year]

---

## How to Use This Log

This is a paper-and-pencil design project. You will design a small
instruction set architecture (ISA) over eight missions, each based on one
section of the Nandsmith guide:

https://nandsmith.com/learn/design-your-own-instruction-set

You do **not** need to build hardware or write a simulator. You will make
design decisions, document them, revise them when later missions force you
to, and prove the result works by hand-assembling and hand-executing a
program in your own ISA.

Complete one mission at a time, in order. Later missions depend on earlier
decisions.

**Format:** Tables, diagrams, and short prose answers. Hand-drawn diagrams
are fine if photographed or embedded clearly.

**Honesty requirement:** If a later mission forces you to change an earlier
decision, that is not a mistake, that is the project working. Document the
revision and explain what forced it.

**Reminder:** Commit and push this file to GitHub after every mission.

---

## Grading Criteria

| Criterion | Weight |
|-----------|--------|
| All eight missions complete with required tables/diagrams | 30% |
| Internal consistency (spec, opcodes, and programs agree) | 25% |
| Justified trade-offs using the guide's vocabulary | 25% |
| Hand-assembly and hand-execution correctness | 10% |
| Final reflection quality | 10% |

---

## Design Brief

Your machine is the **M-12**. Unless your instructor assigns you a
variation, it must satisfy these fixed constraints:

- Fixed **12-bit instruction word**
- Fixed **12-bit data word** (two's complement signed integers)
- Between **4 and 8 general-purpose registers**
- At least **256 words of addressable memory**
- Must be able to execute these four target programs:
  1. `max(a, b)` — larger of two values
  2. `sum_array` — sum of 8 consecutive values in memory
  3. `countdown` — a loop from 7 down to 0
  4. `abs_value` — absolute value of a signed number

These four programs are the test suite for every decision you make. If a
choice makes one of them impossible or absurd, it is the wrong choice.

---

## Resources

| Resource | Link | Used in |
|---|---|---|
| Nandsmith ISA guide | https://nandsmith.com/learn/design-your-own-instruction-set | All missions |
| Nandsmith — MARIE museum | https://nandsmith.com/computers/marie | Optional reference |
| Nandsmith — LC-3 museum | https://nandsmith.com/computers/lc-3 | Optional reference |
| Your course notes on ISA, two's complement, assembly | in class | Missions 01, 03, 06 |

---

## My M-12 at a Glance

Every mission below refers back to this summary.

- **Word sizes:** 12-bit fixed-length instructions, 12-bit two's complement data words.
- **Registers:** 4 general-purpose registers, R0-R3 (2-bit register fields).
- **Memory:** 256 words (addresses 0-255), one memory shared by code and data. The PC starts at 0.
- **Layout rule:** each program's code sits at addresses 0-23, and data sits at address 24 and up.
- **Operand style:** two-address, load/store (`ADD R1, R2` means R1 = R1 + R2; only `LD` and `ST` touch memory).
- **Branches:** compare one register to zero inside the branch instruction (no flags).

---

## Mission 01 · The Contract

**Date completed:** [Date]

### Deliverables

1. **Restated brief.** I am designing the M-12, a small computer. Its fixed
   constraints are:
   - a fixed 12-bit instruction word;
   - a fixed 12-bit data word holding two's complement signed integers;
   - 4 to 8 general-purpose registers (I chose 4);
   - at least 256 words of addressable memory (I chose exactly 256);
   - it must be able to run four target programs: `max(a, b)`, `sum_array`
     (8 values), `countdown` (7 to 0) and `abs_value`.

2. **ISA vs implementation.** The ISA is the promise a machine makes: the
   instructions that exist, how they are encoded as bits, the registers, and
   how memory is addressed. It deliberately leaves out how the hardware does
   the work. The implementation is the actual circuit that keeps the promise.
   Two machines can share an ISA and be built very differently. For example,
   x86 has run on everything from the 1978 8086 to modern out-of-order chips,
   and Intel and AMD processors both implement x86 with different internals.

3. **Required capabilities.**

| Target program | Required capabilities |
|---|---|
| max(a, b) | Load two values, subtract to compare, conditional branch on the result, store the answer |
| sum_array | Load from an address that changes, add, update the address, repeat 8 times (a loop with a backward branch) |
| countdown | Subtract a constant, test for zero, backward branch |
| abs_value | Test whether a value is negative, negate it (0 minus x), conditional branch |

### Experiment (Constraint Change)

**What changed:** The M-12 instruction word shrinks from 12 bits to 8 bits.

**What I expected:**
I expected less room for registers and constants in every instruction, so
programs would need more instructions.

**What actually happened:**
With a 4-bit opcode only 4 bits remain, so an instruction cannot name two
registers and also carry a constant. Loading constants and addresses becomes
very hard and branch distances shrink to a few instructions. sum_array and
abs_value suffer most.

**What I changed / interpretation:**
The instruction word is a fixed budget, so real machines pick a word size
that leaves enough room for opcodes, register names and useful constants all
at once. Too small, and every program needs extra instructions to do what one
wider instruction could do.

### Comprehension Questions

1. The ISA leaves out how the hardware works so that programs keep working
   when the hardware changes or gets faster. It is a promise about behavior,
   not about circuits.
2. Yes. A different instruction set can run on the same physical machine
   through emulation or translation (software that interprets the other
   ISA's instructions), but it is slower than running natively.
3. The most demanding capability is reaching elements at changing addresses
   inside a loop (sum_array), because it needs addressing that can change
   plus a loop that counts.

---

## Mission 02 · Choose Your Operand Style

**Date completed:** [Date]

### Deliverables

1. **Style chosen: two-address.** Each instruction names a destination that
   is also the first source: `ADD R1, R2` means R1 = R1 + R2. Unlike x86's
   two-address style, my arithmetic works on registers only, and separate
   `LD` and `ST` instructions move data to and from memory (load/store).

2. **`c = a + b`** (a at 24, b at 25, c at 26, base address in R0):

```
LDI R0, 24
LD  R1, [R0+0]    ; a
LD  R2, [R0+1]    ; b
ADD R1, R2        ; R1 = a + b
ST  R1, [R0+2]    ; c
```

3. **`max(a, b)`:**

```
LDI  R0, 24
LD   R1, [R0+0]   ; a
LD   R2, [R0+1]   ; b
MOV  R3, R1
SUB  R3, R2       ; R3 = a - b
BLTZ R3, +2       ; if a < b, skip to the second ST
ST   R1, [R0+2]   ; result = a
HALT
ST   R2, [R0+2]   ; result = b
HALT
```

4. **Table:**

| Operand style I chose | Why |
|---|---|
| Two-address, load/store | Two 2-bit register fields plus a 4-bit opcode use only 8 of the 12 bits, which leaves room for offsets and immediates in the other formats. All four target programs fit. |

### Experiment (Constraint Change)

**What changed:** I must use the opposite style, three-address load/store.

**What I expected:**
Fewer instructions per program, but longer, harder-to-encode instructions.

**What actually happened:**
`SUB R3, R1, R2` replaces `MOV R3, R1` plus `SUB R3, R2`, so max drops from
10 instructions to 9. The three register fields take 6 bits plus the 4-bit
opcode, which is 10 bits and still fits in 12, but it leaves only 2 spare
bits, so immediates and offsets would get very small.

**My interpretation:**
With an 8-bit word, an accumulator or stack machine would win, because those
instructions name fewer things and so need fewer bits. Three-address needs the
most bits per instruction and would not fit.

### Comprehension Questions

1. Fewer operands means each instruction needs fewer bits, but any extra
   value has to be copied or moved by another instruction, so programs get
   longer.
2. Separating load/store from arithmetic keeps arithmetic instructions small
   and simple (registers only), so decoding stays fast and the hardware is
   regular.
3. A stack machine would make sum_array most painful, because you cannot step
   through memory by index; you can only reach the top of the stack.

---

## Mission 03 · The Encoding Budget

**Date completed:** [Date]

### Deliverables

1. **Instruction formats** (bit 11 is the leftmost bit):

```
bits:  11-8     7-6    5-4     3-0
R:     opcode | rd   | rs    | 0000 (unused)
I:     opcode | rd   | imm6 (bits 5-0, signed)
M:     opcode | rd   | rs    | off4 (unsigned 0-15)
B:     opcode | rs   | off6 (bits 5-0, signed)
J:     opcode | addr8 (bits 7-0)
```

2. **Opcode table:**

| Mnemonic | Operation | Format | Opcode (binary) | Notes |
|---|---|---|---|---|
| ADD rd, rs | rd = rd + rs | R | 0000 | |
| SUB rd, rs | rd = rd - rs | R | 0001 | |
| AND rd, rs | rd = rd AND rs | R | 0010 | bitwise |
| MOV rd, rs | rd = rs | R | 0011 | |
| LDI rd, imm | rd = imm | I | 0100 | imm is sign-extended |
| ADDI rd, imm | rd = rd + imm | I | 0101 | imm is sign-extended |
| LD rd, [rs+off] | rd = memory[rs + off] | M | 0110 | |
| ST rd, [rs+off] | memory[rs + off] = rd | M | 0111 | |
| BZ rs, off | if rs == 0, PC = PC + 1 + off | B | 1000 | |
| BNZ rs, off | if rs != 0, PC = PC + 1 + off | B | 1001 | |
| BLTZ rs, off | if rs < 0, PC = PC + 1 + off | B | 1010 | |
| JMP addr | PC = addr | J | 1011 | |
| HALT | stop | J | 1111 | addr bits are 0 |

3. **Answers:**

   a. The largest immediate is **+31**, because imm6 is a 6-bit signed number
   (range -32 to 31).

   b. Removing one register bit leaves 1-bit register fields, which can name
   only 2 registers and breaks the 4-register minimum. The freed bit would go
   to the opcode (5 bits, 32 operations), but I only use 13 operations, so it
   would be wasted. I chose 2-bit register fields because 4 registers is the
   minimum allowed, and that leaves 6 bits for constants and offsets.

   c. The operand style from Mission 02 did not have to change: two-address
   fits easily. The encoding forced a different revision. I first imagined
   keeping data at an address like 100 and loading that address with a single
   `LDI`, but imm6 can only reach 31. I revised the plan: data now lives at
   addresses 24 and up, and I reach it with base + offset loads and stores.

### Experiment (Constraint Change)

**What changed:** The register field grows from 2 bits to 3 bits.

**What I expected:**
Less room for immediates and offsets.

**What actually happened:**
R becomes opcode(4) + rd(3) + rs(3) with 2 bits spare. I becomes opcode(4) +
rd(3) + imm5, so the range shrinks from -32..31 to -16..15. M's offset drops
to 2 bits (0-3). B's offset drops to 5 bits, so branches reach less far.

**My interpretation:**
The word has a fixed number of bits, so every bit given to one field is taken
from another. Encoding is always a zero-sum trade-off.

### Comprehension Questions

1. Different instructions need different fields (some name a constant, some
   a memory offset, some two registers), so one format would waste bits or
   leave out information. Real ISAs use several formats and let the opcode
   say which one applies.
2. Keeping fields in the same bit position lets the decoder start reading
   registers before it knows which format it has. In my M-12 the opcode is
   always bits 11-8 and `rd` is always bits 7-6 in the R, I and M formats.
3. With fixed-length instructions, the next instruction is always at PC + 1,
   so fetch and decode are simple. Variable-length instructions pack code
   more tightly, but the hardware must work out where each one ends.

---

## Mission 04 · Registers

**Date completed:** [Date]

### Deliverables

1. **Register table:**

| Number | Name | Purpose | Special behavior |
|---|---|---|---|
| 00 | R0 | General purpose (often a base address) | None |
| 01 | R1 | General purpose | None |
| 10 | R2 | General purpose | None |
| 11 | R3 | General purpose | None |

2. **How many:** 4 registers. That is the minimum allowed, and it needs only
   2 bits per register field, which keeps 6 bits for constants and offsets.
   More registers would mean fewer memory accesses, but wider register fields
   and less room for immediates in a 12-bit word.

3. **Zero register:** No. MIPS and RISC-V hard-wire one register to zero so
   that "move" becomes "add zero" and "compare with zero" needs no constant.
   With only 4 registers a zero register would cost 25% of them. My branches
   already compare against zero (`BZ`, `BNZ`, `BLTZ`), and `LDI Rx, 0`
   produces a zero in one instruction when I need one, so I get most of the
   benefit without losing a register.

4. **Special registers:** Only the program counter (PC). It holds the address
   of the next instruction, and branches and jumps work by changing it. There
   are no flags (branches test a register against zero), no stack pointer and
   no link register, because the four programs have no calls.

### Experiment (Constraint Change)

**What changed:** The register count drops to 4. My design already uses 4, so
I ran the experiment as dropping to 3.

**What I expected:**
Programs that keep many values alive at once would suffer.

**What actually happened:**
sum_array suffers most. It needs a pointer, a running sum, a loop counter and
a temporary, which is all four registers. With 3 I would have to keep the
counter in memory and use an extra `LD` and `ST` on every pass through the
loop.

**My interpretation:**
Modern CPUs have 16 or 32 registers because more registers mean fewer slow
memory accesses. They don't have 128 because every register costs bits in
each instruction, adds hardware, and makes saving registers on a task switch
or call expensive.

### Comprehension Questions

1. With a hard-wired zero register, `ADD Rd, Rs, R0` copies Rs into Rd, so the
   machine needs no separate move instruction.
2. Branches and jumps work by changing the PC, so they must be able to read
   and write it.
3. Each saved register costs a store before the call and a load after it, so
   saving many registers makes calls slow.

---

## Mission 05 · Addressing Modes

**Date completed:** [Date]

### Deliverables

1. **Modes chosen:**

| Mode | Syntax example | Effective address calculation | Used for |
|---|---|---|---|
| Immediate | `LDI R0, 24` | The value is inside the instruction (no memory access) | Constants, base addresses, `ADDI` |
| Base + offset | `LD R3, [R0+0]` | register + off4 (0 to 15) | Arrays and data in memory |
| PC-relative | `BNZ R2, -5` | PC + 1 + off6 | Branches and loops |
| Absolute | `JMP 12` | addr8 | Jumps |

2. **Element `i` of an array starting at `base`:** put the base address in a
   register, add `i` with `ADDI` (or step the register by 1 each pass), then
   `LD Rd, [Rbase+0]`. Here is `sum_array` (8 values at 24-31, sum stored at
   32):

```
 0: LDI  R0, 24       ; pointer
 1: LDI  R1, 0        ; sum
 2: LDI  R2, 8        ; counter
 3: LD   R3, [R0+0]   ; LOOP: load element
 4: ADD  R1, R3
 5: ADDI R0, 1
 6: ADDI R2, -1
 7: BNZ  R2, -5       ; back to 3
 8: ST   R1, [R0+0]   ; R0 is now 32
 9: HALT
```

3. **Modes I did not choose.** Memory-indirect addressing needs two memory
   reads per access, which is slow and complicates the machine. Indexed
   addressing with a second register needs another register field in every
   instruction, and the 12-bit word cannot afford that. Base + offset gives
   the same array access with no extra field. This follows the RISC approach
   of offering one or two modes and building the rest from ordinary
   instructions.

4. **Rule for 8 values.** My ISA supports a loop over memory: the pointer
   moves by 1 each pass and `BNZ` repeats while the counter is not zero. So
   unrolling 8 copies is not needed. The loop is only 5 instructions and works
   for any count.

### Experiment (Constraint Change)

**What changed:** My only addressing mode becomes direct.

**What I expected:**
Arrays would get awkward.

**What actually happened:**
Each `LD` would carry a fixed address, so the only way to read 8 values is 8
separate loads: `LD R3, 24`, `ADD`, `LD R3, 25`, `ADD`, and so on, which is 16
straight-line instructions. There is no way to loop over memory, because the
address inside an instruction never changes. The program also stops working
for any array length other than 8.

**My interpretation:**
Load/store ISAs keep addressing simple so decoding is fast and the hardware
stays regular. They use a register as a changing pointer (base + offset) to
get back the flexibility.

### Comprehension Questions

1. Immediate means the value itself is in the instruction. Direct means the
   instruction holds the address where the value lives.
2. Register-indirect lets the program change the address by changing a
   register, so one loop can walk through an array.
3. PC-relative branches refer to a distance from the current instruction
   instead of a fixed address, so the code works wherever it is loaded in
   memory.

---

## Mission 06 · Control Flow

**Date completed:** [Date]

### Deliverables

1. **Branch mechanism:** The branch instruction compares one register to zero
   itself. There are no flags. This is a simplified form of the
   compare-inside-the-branch approach that MIPS and RISC-V use.

2. **Control-flow table:**

| Mnemonic | Operation | Format | Opcode | Condition |
|---|---|---|---|---|
| BZ rs, off | PC = PC + 1 + off | B | 1000 | rs == 0 |
| BNZ rs, off | PC = PC + 1 + off | B | 1001 | rs != 0 |
| BLTZ rs, off | PC = PC + 1 + off | B | 1010 | rs < 0 |
| JMP addr | PC = addr | J | 1011 | always |

3. **`countdown`:**

```
 0: LDI  R0, 7
 1: ADDI R0, -1     ; LOOP: decrement
 2: BNZ  R0, -2     ; exit test: repeat while R0 != 0
 3: HALT
```

   The loop label is address 1. The decrement is `ADDI R0, -1`. The exit
   condition is R0 reaching 0, which makes `BNZ` fall through to `HALT`.

4. **Calls:** My ISA has no call instruction and no link register, because
   none of the four target programs needs one. A call would need somewhere to
   save the return address, for example a `JAL` instruction that writes
   PC + 1 into a link register (or pushes it on a stack).

### Experiment (Constraint Change)

**What changed:** Branching switches to flags set by the ALU.

**What I expected:**
Branches would be shorter but would depend on hidden state.

**What actually happened:**
Arithmetic would set Zero and Negative flags, and branches would test them.
`countdown` becomes `ADDI R0, -1` followed by `BNE LOOP`. The branch no
longer needs a register field, so it can hold a bigger offset. But every
arithmetic instruction overwrites the flags, so the flag-setting instruction
must sit right before the branch.

**My interpretation:**
MIPS and RISC-V skip flags because flags are hidden shared state: instructions
that look unrelated depend on each other, which makes pipelining and
reordering harder. Comparing registers inside the branch keeps every
instruction self-contained.

### Comprehension Questions

1. A loop repeats code that appears earlier, so the PC has to go back to an
   earlier address, which is a backward branch.
2. A branch is conditional (it changes the PC only if a test is true), while a
   jump always happens.
3. A call must come back to the instruction after it, so the return address
   has to be saved somewhere, in a link register or on a stack.

---

## Mission 07 · The Assembler

**Date completed:** [Date]

### Deliverables

1. **Syntax rules:**

| Element | Syntax rule | Example |
|---|---|---|
| Instructions | Mnemonic, then operands separated by commas | `ADD R1, R2` |
| Registers | R0 to R3 | `R2` |
| Immediates | Plain decimal, optional minus sign | `-1`, `24` |
| Labels | Name followed by a colon at the start of a line | `LOOP:` |
| Comments | Start with a semicolon | `; decrement` |

2. **Data directives:** `.word N` places the 12-bit value N in the next memory
   word. The M-12 has no bytes (every word is 12 bits), so there is no
   `.byte`.

3. **Two-pass algorithm:**
   - **Pass 1** goes through the file counting addresses and records each
     label and its address in a symbol table. It encodes nothing.
   - **Pass 2** goes through again and encodes each instruction using the
     opcode table. When an operand is a label, it looks up the address. For a
     branch it computes offset = target - (branch address + 1) and puts that in
     the offset field.

4. **Forward reference:**

```
 0:         LDI  R0, 24
 1:         LD   R1, [R0+0]
 2:         LD   R2, [R0+1]
 3:         MOV  R3, R1
 4:         SUB  R3, R2
 5:         BLTZ R3, ELSE
 6:         ST   R1, [R0+2]
 7:         HALT
 8: ELSE:   ST   R2, [R0+2]
 9:         HALT
```

   Pass 1 records ELSE = 8. In pass 2 the branch at address 5 gets offset
   8 - (5 + 1) = +2, which is 000010 in 6 bits. With rs = R3 (binary 11), the
   instruction is 1010 11 000010 = 1010 1100 0010 = hex AC2.

### Experiment (Constraint Change)

**What changed:** The assembler becomes one-pass.

**What I expected:**
Branches to labels defined later in the file would fail.

**What actually happened:**
At the `BLTZ R3, ELSE` line the assembler has not seen `ELSE` yet, so it cannot
compute the offset. `max` and `abs_value` no longer assemble, because both
branch forward. `countdown` and `sum_array` still assemble, because their
branches go backward to labels the assembler has already seen.

**My interpretation:**
A one-pass assembler would have to leave the offset blank, remember where it
is, and come back and fill it in (backpatching) when the label is finally
defined.

### Comprehension Questions

1. A label can be used before it is defined, so the assembler needs every
   label's address before it can encode all the branches. One pass to collect
   them and a second to encode is the simplest way.
2. A mnemonic stands for an instruction the machine executes. A directive
   tells the assembler to do something, such as place data, and produces no
   instruction.
3. It should report an error naming the unknown mnemonic and its line, and
   not produce machine code for that line.

---

## Mission 08 · Validation

**Date completed:** [Date]
**Final checkpoint passed:** [Yes / No]

### Deliverables

1. **Program chosen:** `countdown`.

```
 0: LDI  R0, 7
 1: ADDI R0, -1    ; LOOP
 2: BNZ  R0, -2
 3: HALT
```

2. **Hand-assembly:**

| Address | Assembly | Machine code (binary) | Machine code (hex) |
|---|---|---|---|
| 0 | LDI R0, 7 | 0100 00 000111 | 407 |
| 1 | ADDI R0, -1 | 0101 00 111111 | 53F |
| 2 | BNZ R0, -2 | 1001 00 111110 | 93E |
| 3 | HALT | 1111 0000 0000 | F00 |

   For the branch at address 2: target = 2 + 1 + (-2) = 1, the `ADDI`. In
   6-bit two's complement, -2 is 111110.

3. **Hand-execution:**

| Step | PC | Instruction executed | Registers changed | Memory changed | Notes |
|---|---|---|---|---|---|
| 1 | 0 | LDI R0, 7 | R0 = 7 | none | |
| 2 | 1 | ADDI R0, -1 | R0 = 6 | none | |
| 3 | 2 | BNZ R0, -2 | none | none | R0 is not 0, so PC = 1 |
| 4 | 1 | ADDI R0, -1 | R0 = 5 | none | |
| 5 | 2 | BNZ R0, -2 | none | none | taken, PC = 1 |
| 6 | 1 | ADDI R0, -1 | R0 = 4 | none | |

4. **Final result:** The loop keeps going until R0 reaches 0. Then `BNZ` is not
   taken, execution reaches `HALT` at address 3, and R0 = 0. This matches what
   `countdown` should do.

### Consistency Checklist

- [x] Every mnemonic in my assembled program appears in my Mission 03 opcode table
- [x] Every register I used appears in my Mission 04 register table
- [x] Every addressing mode I used appears in my Mission 05 table
- [x] Every branch condition I used appears in my Mission 06 table
- [x] My hand-assembled binary matches my Mission 03 format diagrams
- [x] The hand-execution reaches the correct answer

### Experiment (Final Constraint Change)

**What changed:** The instructor adds a fifth target program, `count_ones(x)`,
which counts the number of 1 bits in a 12-bit value.

**What I expected:**
I expected to need shift instructions and a way to test one bit at a time,
which my ISA does not have.

**What actually happened:**
I found a way using only instructions I already have. The trick is
`x = x AND (x - 1)`, which clears the lowest 1 bit each time. Counting how many
times it takes to reach 0 gives the answer (x at 24, result stored at 25):

```
 0:         LDI  R3, 24
 1:         LD   R1, [R3+0]   ; x
 2:         LDI  R2, 0        ; count
 3:         BZ   R1, DONE     ; offset +5
 4: LOOP:   MOV  R0, R1
 5:         ADDI R0, -1
 6:         AND  R1, R0
 7:         ADDI R2, 1
 8:         BNZ  R1, LOOP     ; offset -5
 9: DONE:   ST   R2, [R3+1]
10:         HALT
```

For x = 5 (binary 101): R0 = 4, R1 = 5 AND 4 = 4, count = 1; then R0 = 3,
R1 = 4 AND 3 = 0, count = 2. The result is 2, which is correct. It works only
because I included `AND` in the ISA.

**My interpretation:**
Designing before knowing every program taught me that a small instruction set
can cover more than I expected, but one missing instruction (`AND`) would have
made this program very hard. Real ISAs grow extensions for the same reason.
For example, x86 later added a dedicated `POPCNT` instruction because counting
bits is common. Extensions are added for speed and convenience, not for power.

### Comprehension Questions

1. `sum_array` came closest to being impossible. It needed all four registers,
   base + offset addressing and a loop, so removing any one of those would
   have broken it.
2. I would make constants and addresses easier to reach, for example with a
   wider immediate. The 6-bit immediate forced data to live at addresses 24
   and up and drove many later choices.
3. Turing complete means a machine can compute anything computable, given
   unlimited memory and time. Surprisingly little is needed: even `subleq`
   (subtract, and branch if the result is less than or equal to zero) is
   enough. The M-12 has arithmetic, memory and conditional branches, so it has
   the needed capabilities. Strictly, its 256 words of memory are finite, so it
   is Turing complete only in principle.

---

## Final Reflection

**Length:** 400–700 words total. Complete prose. No bullet points.

### Prompt 1: The Trade-Off Spiral

You made eight decisions, and later decisions kept forcing you to revisit
earlier ones. **Describe the most important revision you made and why the
constraint forced it.** What does this tell you about why real instruction
sets look the way they do?

### My Response

The most important revision I made came from the size of the immediate field.
In Mission 02 I chose a two-address style because it let me name two registers
in only four bits and keep a four-bit opcode. When I drew the encoding in
Mission 03, that left six bits for immediates, so the largest constant `LDI`
can load is 31. At first I imagined placing data wherever I liked, for example
at address 100, and loading that address with one `LDI`. That is impossible,
because 100 does not fit in a signed six-bit field. The constraint forced me
to move all data to addresses 24 and up and to use base-plus-offset loads, so
I could build a base address with `LDI` and reach nearby words with a
four-bit offset. That decision shaped Mission 05, where I rejected direct
addressing for arrays, and Mission 08, where every program starts by loading
a base pointer. I think real instruction sets look the way they do for the same
reason: every field competes for the same bits, so designers add formats,
addressing modes and even extra instructions to work around the limits their
encodings create.

### Prompt 2: From Lecture to Design

You studied ISAs in class before this project. **What did you know about
instruction sets that turned out not to matter when you had to design one?
What did you not know that turned out to matter most?**

### My Response

Before this project I knew the vocabulary of instruction sets, including
operands, registers and addressing modes, and I could trace assembly written
by someone else. What turned out not to matter was memorizing the instructions
of any particular machine, because once I had to design my own, the reasons
behind each choice mattered far more than the names. What I did not know, and
what mattered most, was how strictly the bit budget limits everything. In
lecture a register field or an immediate is just a box in a diagram. In
practice, giving one more bit to registers took a bit from the immediate, and
I had to recount the bits every time I added an instruction. I also did not
appreciate how much a design depends on the programs it must run. `max` and
`abs_value` only worked once I had a branch on a negative value, and
`sum_array` only worked once I had base-plus-offset loads.

### Prompt 3: The Honest Limitation

You never built this machine. You never watched its datapath move or its
decoder fire. **What could still be wrong with your ISA that paper design
cannot reveal?** What would a real construction or simulator expose?

### My Response

Paper design cannot show me whether my machine would really work. I never
built a decoder, so I could have given two instructions overlapping encodings
or forgotten a case, and nothing would complain. I also never ran the machine,
so my hand-executed `countdown` proves only one path through one program. A
simulator would expose edge cases I only noticed in passing. `SUB` can overflow
when a and b have opposite signs and large sizes, so `max` could return the
wrong answer, and `abs_value` of -2048 cannot be represented because there is
no +2048 in 12 bits. A real build would also show costs I treated
abstractly, such as how many memory accesses an `LD` needs and whether a
PC-relative branch fits in one clock cycle. Finally, I assembled everything by
hand, so I may have flipped a bit somewhere, and an automatic assembler and
simulator would catch that immediately.

---

## Submission Checklist

Before submitting, confirm:

- [ ] All eight mission sections complete
- [ ] Every mission has its required tables and diagrams
- [ ] Every mission has a documented constraint-change experiment
- [ ] Every mission's comprehension questions are answered in my own words
- [ ] Mission 08 hand-assembly and hand-execution tables are complete
- [ ] The Consistency Checklist in Mission 08 is checked
- [ ] Final reflection is 400–700 words in complete prose
- [ ] This file is committed and pushed to GitHub
- [ ] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only read an instruction set, you read a spec. If you can
> justify why every bit is where it is, you designed one."
