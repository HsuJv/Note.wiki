# Gcc Inline Asm

## Content

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Gcc Inline Asm](#gcc-inline-asm)
  - [Content](#content)
  - [Overview](#overview)
  - [Inline Assembly Expression](#inline-assembly-expression)
  - [Constraints and Decorations](#constraints-and-decorations)

<!-- /code_chunk_output -->

## Overview

- In many senses that we are developing some system or kernel modules, the high-level programming language cannot take the place of assembly. But on the other hand, it's hard for us to give up the advance and the convenience of the high-level programming language.
- Thus we need a solution to combine the C (or any other high-level programming language) with assembly. And the GCC inline ASM mechanism do this work helpfully.
- GCC has provided keywords to combine inline assembly statements. For example `#define nop() __asm__ __volatile__ ("nop \n\t")`

## Inline Assembly Expression

- Inline assembly in GNU C consists of four components, split by `:`
    - `instruction:output:input:clobbered register`
    - Instruction: the assembly itself, the format is similar to AT&T assembly. Assembly instructions are enclosed in pairs of quotation. If two or more instructions in one pair, `\n` or `;` is needed to separate them, otherwise `\t` is needed if in different pairs. Another `%` is needed before registers, e.g. `"movl $1, %%eax \n\t"`
    - Output: the output part of the instruction. Format as `"constraint"(expression)`, split by a comma. constraint: can be decorated by both `=` or `+`, `=` means that this is a pure output, and `+` means that this is used both for output and input. For more details, see [Constraints and Decorations](#constraints-and-decorations)
    - Input: the input part of the instruction. Format as `"constraint"(expression)`, split by a comma. The `=` and `+` are prohibited in the input constraint, thus this part is read-only.
    - clobbered register: declaim the registers, memory, and flags that will be modified in the instructions
        - registers: list the registers that neither input nor output but uses in the instructions. Then the compiler will protect them in the inline process.
        - memory: if the constructions have modified the memory, `"memory"` should be declaimed to trigger a write-through
        - flags: use `"cc"` if the rflags register has changed.

## Constraints and Decorations

- Every expression of input and output should specify their constraints. Constraint can be subdivided into register constraints, memory constraints, and immediate constraints
    - register constraints: the carrier of the expression is a register. This register can be specified explicitly or be assigned by the compiler.
        <table>
        <caption>Table of Common Constraints</caption>
        <tr>
            <th>short</th>
            <th>description</th>
            <th>short</th>
            <th>description</th>
        </tr>
        <tr>
            <td>r</td>
            <td>any input/output registers</td>
            <td>d</td>
            <td>rdx/edx/dx/dl</td>
        </tr>
        <tr>
            <td>q</td>
            <td>eax/ebx/ecx/edx</td>
            <td>D</td>
            <td>rdi/edi/di</td>
        </tr>
        <tr>
            <td>g</td>
            <td>any registers or memory</td>
            <td>S</td>
            <td>rsi/esi/si</td>
        </tr>
        <tr>
            <td>m</td>
            <td>memory</td>
            <td>f</td>
            <td>xmms</td>
        </tr>
        <tr>
            <td>a</td>
            <td>rax/eax/ax/al</td>
            <td>i</td>
            <td>an immediate integer</td>
        </tr>
        <tr>
            <td>b</td>
            <td>rbx/ebx/bx/bl</td>
            <td>f</td>
            <td>an immediate float<br></td>
        </tr>
        <tr>
            <td>c</td>
            <td>rcx/ecx/cx/cl</td>
            <td></td>
            <td></td>
        </tr>
        </table>
    - memory constraints: the carrier of the expression should be a memory, use `m`.
    - immediate constraints: the expression is an imeediate and should not be store in any registers and memory.
- Decorations can be used only in the output part. Apart from `+` and `=`, there is `&`, which ought to after the `+` or `=`. The decoration `&` tells the compiler that this output expression should be assigned a register ahead of any input expression. Otherwise, the compiler will first assign register for input expressions.
- Ordered Placeholder: Use `%0` to specify the first output expression, `%1` to the second and so on. The input expressions are numbered straightly after the output expressions.
