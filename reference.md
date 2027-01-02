---
# SPDX-FileCopyrightText: 2027 Pedro J. Martinez-Ferrer
# SPDX-License-Identifier: CC-BY-NC-SA-4.0
pagetitle: RISC-V · EC · FIB · UPC
title: '[Guia de referència RISC-V (RV32IMF_Zicsr i RARS)]{.ca}
  [Guía de referencia RISC-V (RV32IMF_Zicsr y RARS)]{.es}
  [RISC-V Reference Guide (RV32IMF_Zicsr and RARS)]{.en}'
subtitle: Estructura de Computadors (EC) · Facultat d'Informàtica de Barcelona (FIB) · Universitat Politècnica de Catalunya (UPC)
---

:::: top
::: nav
[Català](#ca) [Español](#es) [English](#en) [PDF](reference-ca.pdf){.ca}[PDF](reference-es.pdf){.es}[PDF](reference-en.pdf){.en}
:::

::: rights
© 2027 Pedro J. Martinez-Ferrer [i professorat d'EC]{.ca}[y profesorado de EC]{.es}[and EC teaching staff]{.en} · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) · [GitHub](https://github.com/estructura-de-computadors/risc-v-reference)
:::
::::

```{=html}
<script>
// The address chooses the language: index.html#es, index.html#en. Catalan otherwise.
const show = () => document.documentElement.lang = (location.hash.match(/^#(es|en)$/) || [, "ca"])[1];
addEventListener("hashchange", show); show();
</script>
```

:::::: side
::::: col

:::: {.box .registers}

## [Registres]{.ca}[Registros]{.es}[Registers]{.en}

| ISA | ABI | [Propòsit]{.ca}[Propósito]{.es}[Purpose]{.en} | *Saver* |
|:---|:---|:------|:---|
| `x0` | `zero` | [Valor constant zero]{.ca}[Valor constante cero]{.es}[Constant value zero]{.en} | — |
| `x1` | `ra` | [Adreça de retorn (*return address*)]{.ca}[Dirección de retorno (*return address*)]{.es}[Return address]{.en} | Caller |
| `x2` | `sp` | [Punter de pila (*stack pointer*)]{.ca}[Puntero de pila (*stack pointer*)]{.es}[Stack pointer]{.en} | Callee |
| `x3` | `gp` | [Punter global (*global pointer*)]{.ca}[Puntero global (*global pointer*)]{.es}[Global pointer]{.en} | — |
| `x4` | `tp` | [Punter de fil (*thread pointer*)]{.ca}[Puntero de hilo (*thread pointer*)]{.es}[Thread pointer]{.en} | — |
| `x5`–`x7` | `t0`–`t2` | [Temporals]{.ca}[Temporales]{.es}[Temporaries]{.en} | Caller |
| `x8` | `s0`/`fp` | [Segur / Punter de marc (*frame pointer*)]{.ca}[Seguro / Puntero de marco (*frame pointer*)]{.es}[Saved / Frame pointer]{.en} | Callee |
| `x9` | `s1` | [Segur]{.ca}[Seguro]{.es}[Saved]{.en} | Callee |
| `x10`–`x11` | `a0`–`a1` | [Arguments / Valors de retorn]{.ca}[Argumentos / Valores de retorno]{.es}[Arguments / Return values]{.en} | Caller |
| `x12`–`x17` | `a2`–`a7` | [Arguments]{.ca}[Argumentos]{.es}[Arguments]{.en} | Caller |
| `x18`–`x27` | `s2`–`s11` | [Segurs]{.ca}[Seguros]{.es}[Saved]{.en} | Callee |
| `x28`–`x31` | `t3`–`t6` | [Temporals]{.ca}[Temporales]{.es}[Temporaries]{.en} | Caller |

- [**Registre "segur"** o **"preservat"** (*callee-saver*): la subrutina l'ha de preservar]{.ca}[**Registro "seguro"** o **"preservado"** (*callee-saver*): la subrutina lo debe preservar]{.es}[**"Saved"** or **"preserved" register** (*callee-saver*): the subroutine must preserve it]{.en}
- [**Registre "temporal"** (*caller-saver*): la subrutina pot modificar-lo]{.ca}[**Registro "temporal"** (*caller-saver*): la subrutina puede modificarlo]{.es}[**"Temporary" register** (*caller-saver*): the subroutine may modify it]{.en}
::::

:::: {.box .notation}

## [Notació]{.ca}[Notación]{.es}[Notation]{.en}

| [Símbol]{.ca}[Símbolo]{.es}[Symbol]{.en} | [Significat]{.ca}[Significado]{.es}[Meaning]{.en} |
|:---|:------|
| M~w~[a], M~h~[a], M~b~[a] | [Paraula (*word*), mitja paraula (*half*), byte a l'adreça a]{.ca}[Palabra (*word*), media palabra (*half*), byte en la dirección a]{.es}[Word, half, byte at address a]{.en} |
| SignExt(), ZeroExt() | [Extensió de signe, extensió amb zeros]{.ca}[Extensión de signo, extensión con ceros]{.es}[Sign extension, zero extension]{.en} |
| (ℤ), (ℕ) | [Operands enters (amb signe), naturals]{.ca}[Operandos enteros (con signo), naturales]{.es}[Integer (signed), natural (unsigned) operands]{.en} |
| <<; >>, >>> | [Desplaçament a l'esquerra; dreta lògic, dreta aritmètic]{.ca}[Desplazamiento a la izquierda; derecha lógico, derecha aritmético]{.es}[Shift left; right logical, right arithmetic]{.en} |
| ∧, ∨, ⊕, [x]{.bar} | [Operació bit a bit: *and*, *or*, *xor*, *not*]{.ca}[Operación bit a bit: *and*, *or*, *xor*, *not*]{.es}[Bitwise *and*, *or*, *xor*, *not*]{.en} |
| c ? a : b | [Si c és cert, a; si no, b]{.ca}[Si c es cierto, a; si no, b]{.es}[If c is true, a; otherwise, b]{.en} |
| \@label | [Adreça de l'etiqueta (*label*)]{.ca}[Dirección de la etiqueta (*label*)]{.es}[Address of the label]{.en} |
| hi~20~(), lo~12~() | [20 bits superiors, 12 bits inferiors d'un valor de 32 bits]{.ca}[20 bits superiores, 12 bits inferiores de un valor de 32 bits]{.es}[Upper 20 bits, lower 12 bits of a 32-bit value]{.en} |
| `imm12`, `imm20` | [Immediats: 12 bits amb signe (−2048 a 2047), 20 bits superiors]{.ca}[Inmediatos: 12 bits con signo (−2048 a 2047), 20 bits superiores]{.es}[Immediates: signed 12 bits (−2048 to 2047), upper 20 bits]{.en} |
| `offset`, `offset13`, `offset21` | [*Offsets* en bytes amb signe: 12 bits (des de `rs1`), 13 i 21 bits (de PC a `label`)]{.ca}[*Offsets* en bytes con signo: 12 bits (desde `rs1`), 13 y 21 bits (de PC a `label`)]{.es}[Signed byte offsets: 12 bits (from `rs1`), 13 and 21 bits (from PC to `label`)]{.en} |
| `shamt` | [Nombre de bits a desplaçar (*shift amount*): 0 a 31]{.ca}[Número de bits a desplazar (*shift amount*): 0 a 31]{.es}[Number of bits to shift (shift amount): 0 to 31]{.en} |
::::

:::: {.box .block}

## [Bloc d'activació]{.ca}[Bloque de activación]{.es}[Activation block (stack frame)]{.en}

```{=html}
<table class="bits stack">
<tr><th>sp →</th><td class="b"><span class="ca">Var. locals (vectors, matrius, <i>structs</i>)</span><span class="es">Var. locales (vectores, matrices, <i>structs</i>)</span><span class="en">Local vars. (vectors, matrices, structs)</span></td><td><span class="ca">@ baixes</span><span class="es">@ bajas</span><span class="en">low @</span></td></tr>
<tr><th></th><td class="g"><span class="ca">Registres segurs</span><span class="es">Registros seguros</span><span class="en">Saved registers</span> (<code>s0</code>, <code>s1</code>…)</td><td></td></tr>
<tr><th>size−4(sp)</th><td class="a"><code>ra</code></td><td><span class="ca">@ altes</span><span class="es">@ altas</span><span class="en">high @</span></td></tr>
</table>
```

- [Variables locals en ordre de declaració i alineades; escalars només si s'usa `&` o falten registres]{.ca}[Variables locales en orden de declaración y alineadas; escalares sólo si se usa `&` o faltan registros]{.es}[Local variables in declaration order and aligned; scalars only if `&` is used or registers run out]{.en}
- [`ra`: es guarda només si la subrutina en crida una altra]{.ca}[`ra`: se guarda solo si la subrutina llama a otra]{.es}[`ra`: saved only if the subroutine calls another one]{.en}
- [`size`: múltiple de 4; `addi sp, sp, -size` a l'inici i `addi sp, sp, size` al final]{.ca}[`size`: múltiplo de 4; `addi sp, sp, -size` al inicio y `addi sp, sp, size` al final]{.es}[`size`: multiple of 4; `addi sp, sp, -size` at the start and `addi sp, sp, size` at the end]{.en}
::::

:::::
::::: col

:::: {.box .base .ops}

## [Instruccions RV32I]{.ca}[Instrucciones RV32I]{.es}[RV32I instructions]{.en}

### [Aritmètica]{.ca}[Aritmética]{.es}[Arithmetic]{.en}

| [Instrucció]{.ca}[Instrucción]{.es}[Instruction]{.en} | [Operació]{.ca}[Operación]{.es}[Operation]{.en} | [Nom]{.ca}[Nombre]{.es}[Name]{.en} | [Format]{.ca .en}[Formato]{.es} |
|:---|:-----|:---|:-:|
| `add   rd, rs1, rs2`   | rd ← rs1 + rs2            | *add*                  | R     |
| `addi  rd, rs1, imm12` | rd ← rs1 + SignExt(imm12) | *add immediate*        | I     |
| `sub   rd, rs1, rs2`   | rd ← rs1 − rs2            | *subtract*             | R     |
| `lui   rd, imm20`      | rd ← imm20 << 12          | *load upper imm.*      | U     |
| `auipc rd, imm20`      | rd ← PC + (imm20 << 12)   | *add upper imm. to PC* | U     |

### [Lògica bit a bit]{.ca}[Lógica bit a bit]{.es}[Bitwise logic]{.en}

|                        |                           |                          |       |
|:---|:-----|:---|:-:|
| `and   rd, rs1, rs2`   | rd ← rs1 ∧ rs2            | *and*                    | R     |
| `andi  rd, rs1, imm12` | rd ← rs1 ∧ SignExt(imm12) | *and immediate*          | I     |
| `or    rd, rs1, rs2`   | rd ← rs1 ∨ rs2            | *or*                     | R     |
| `ori   rd, rs1, imm12` | rd ← rs1 ∨ SignExt(imm12) | *or immediate*           | I     |
| `xor   rd, rs1, rs2`   | rd ← rs1 ⊕ rs2             | *exclusive or*           | R     |
| `xori  rd, rs1, imm12` | rd ← rs1 ⊕ SignExt(imm12)  | *exclusive or imm.*      | I     |

### [Desplaçament de bits]{.ca}[Desplazamiento de bits]{.es}[Bit shifts]{.en}

|                        |                       |                            |       |
|:---|:-----|:---|:-:|
| `sll   rd, rs1, rs2`   | rd ← rs1 << rs2[4:0]  | *shift left logical*       | R     |
| `slli  rd, rs1, shamt` | rd ← rs1 << shamt     | *shift left logical imm.*  | I     |
| `srl   rd, rs1, rs2`   | rd ← rs1 >> rs2[4:0]  | *shift right logical*      | R     |
| `srli  rd, rs1, shamt` | rd ← rs1 >> shamt     | *shift right log. imm.*    | I     |
| `sra   rd, rs1, rs2`   | rd ← rs1 >>> rs2[4:0] | *shift right arithmetic*   | R     |
| `srai  rd, rs1, shamt` | rd ← rs1 >>> shamt    | *shift right arith. imm.*  | I     |

### [Comparació]{.ca}[Comparación]{.es}[Comparison]{.en}

|                        |                                         |                               |       |
|:---|:-----|:---|:-:|
| `slt   rd, rs1, rs2`   | rd ← (rs1 < rs2) ? 1 : 0 (ℤ)            | *set less than*               | R     |
| `sltu  rd, rs1, rs2`   | rd ← (rs1 < rs2) ? 1 : 0 (ℕ)            | *set less than unsig.*        | R     |
| `slti  rd, rs1, imm12` | rd ← (rs1 < SignExt(imm12)) ? 1 : 0 (ℤ) | *set less than imm.*          | I     |
| `sltiu rd, rs1, imm12` | rd ← (rs1 < SignExt(imm12)) ? 1 : 0 (ℕ) | *set less than imm. unsig.*   | I     |

### [Lectura i escriptura]{.ca}[Lectura y escritura]{.es}[Load and store]{.en}

|                          |                                           |                      |       |
|:---|:-----|:---|:-:|
| `lw    rd, offset(rs1)`  | rd ← M~w~[rs1 + SignExt(offset)]          | *load word*          | I     |
| `lh    rd, offset(rs1)`  | rd ← SignExt(M~h~[rs1 + SignExt(offset)]) | *load half*          | I     |
| `lhu   rd, offset(rs1)`  | rd ← ZeroExt(M~h~[rs1 + SignExt(offset)]) | *load half unsigned* | I     |
| `lb    rd, offset(rs1)`  | rd ← SignExt(M~b~[rs1 + SignExt(offset)]) | *load byte*          | I     |
| `lbu   rd, offset(rs1)`  | rd ← ZeroExt(M~b~[rs1 + SignExt(offset)]) | *load byte unsigned* | I     |
| `sw    rs2, offset(rs1)` | M~w~[rs1 + SignExt(offset)]<br class="pdf"> ← rs2         | *store word*         | S     |
| `sh    rs2, offset(rs1)` | M~h~[rs1 + SignExt(offset)]<br class="pdf"> ← rs2[15:0]   | *store half*         | S     |
| `sb    rs2, offset(rs1)` | M~b~[rs1 + SignExt(offset)]<br class="pdf"> ← rs2[7:0]    | *store byte*         | S     |
::::

:::::
::::: col

:::: {.box .formats}

## [Formats d'instrucció]{.ca}[Formatos de instrucción]{.es}[Instruction formats]{.en}

```{=html}
<table class="bits">
<tr><th></th><td>31–25</td><td>24–20</td><td>19–15</td><td>14–12</td><td>11–7</td><td>6–0</td></tr>
<tr><th>R</th><td class="a">funct7</td><td class="b">rs2</td><td class="b">rs1</td><td class="a">funct3</td><td class="b">rd</td><td class="g">opcode</td></tr>
<tr><th>I</th><td colspan="2" class="a">imm[11:0]</td><td class="b">rs1</td><td class="a">funct3</td><td class="b">rd</td><td class="g">opcode</td></tr>
<tr><th>S</th><td class="a">imm[11:5]</td><td class="b">rs2</td><td class="b">rs1</td><td class="a">funct3</td><td class="a">imm[4:0]</td><td class="g">opcode</td></tr>
<tr><th>B</th><td class="a">imm[12|10:5]</td><td class="b">rs2</td><td class="b">rs1</td><td class="a">funct3</td><td class="a">imm[4:1|11]</td><td class="g">opcode</td></tr>
<tr><th>U</th><td colspan="4" class="a">imm[31:12]</td><td class="b">rd</td><td class="g">opcode</td></tr>
<tr><th>J</th><td colspan="4" class="a">imm[20|10:1|11|19:12]</td><td class="b">rd</td><td class="g">opcode</td></tr>
</table>
```

- [**opcode**: codi d'operació; **imm**: immediat]{.ca}[**opcode**: código de operación; **imm**: inmediato]{.es}[**opcode**: operation code; **imm**: immediate]{.en}
- [**rs1, rs2**: registres font; **rd**: registre destinació]{.ca}[**rs1, rs2**: registros fuente; **rd**: registro destino]{.es}[**rs1, rs2**: source registers; **rd**: destination register]{.en}
- [**funct3, funct7**: camps de funció (extensions de l'opcode)]{.ca}[**funct3, funct7**: campos de función (extensiones del opcode)]{.es}[**funct3, funct7**: function fields (extensions of the opcode)]{.en}
::::

:::: {.box .encoding}

## [Codificació]{.ca}[Codificación]{.es}[Encoding]{.en}

| [Instrucció]{.ca}[Instrucción]{.es}[Instruction]{.en} | [Format]{.ca}[Formato]{.es}[Format]{.en} | opcode | funct3 | funct7 |
|:------|:-:|:-:|:-:|:-:|
| `add  rd, rs1, rs2`     | R      | `0x33` | `0x0`  | `0x00` |
| `sub  rd, rs1, rs2`     | R      | `0x33` | `0x0`  | `0x20` |
| `slt  rd, rs1, rs2`     | R      | `0x33` | `0x2`  | `0x00` |
| `addi rd, rs1, imm12`   | I      | `0x13` | `0x0`  | —      |
| `lw   rd, offset(rs1)`  | I      | `0x03` | `0x2`  | —      |
| `sw   rs2, offset(rs1)` | S      | `0x23` | `0x2`  | —      |
| `lui  rd, imm20`        | U      | `0x37` | —      | —      |
::::

:::: {.box .jumps .ops}

## [Salts RV32I]{.ca}[Saltos RV32I]{.es}[RV32I branches and jumps]{.en}

### [Salt condicional]{.ca}[Salto condicional]{.es}[Conditional branch]{.en}

| [Instrucció]{.ca}[Instrucción]{.es}[Instruction]{.en} | [Operació]{.ca}[Operación]{.es}[Operation]{.en} | [Nom]{.ca}[Nombre]{.es}[Name]{.en} | [Format]{.ca .en}[Formato]{.es} |
|:---|:-----|:---|:-:|
| `beq  rs1, rs2, label` | rs1 == rs2 ?<br class="pdf">PC ← PC + SignExt(offset13)     | *branch equal*                     | B     |
| `bne  rs1, rs2, label` | rs1 != rs2 ?<br class="pdf">PC ← PC + SignExt(offset13)     | *branch not equal*                 | B     |
| `blt  rs1, rs2, label` | rs1 < rs2 ?<br class="pdf">PC ← PC + SignExt(offset13) (ℤ)  | *branch less than*                 | B     |
| `bge  rs1, rs2, label` | rs1 >= rs2 ?<br class="pdf">PC ← PC + SignExt(offset13) (ℤ) | *branch greater or equal*          | B     |
| `bltu rs1, rs2, label` | rs1 < rs2 ?<br class="pdf">PC ← PC + SignExt(offset13) (ℕ)  | *branch less than unsig.*          | B     |
| `bgeu rs1, rs2, label` | rs1 >= rs2 ?<br class="pdf">PC ← PC + SignExt(offset13) (ℕ) | *branch greater or equal unsig.*   | B     |

### [Salt incondicional]{.ca}[Salto incondicional]{.es}[Unconditional jump]{.en}

|                        |                                                               |                          |       |
|:---|:-----|:---|:-:|
| `jal  rd, label`       | rd ← PC + 4;<br>PC ← PC + SignExt(offset21)                   | *jump and link*          | J     |
| `jalr rd, offset(rs1)` | PC ← (rs1 + SignExt(offset)) ∧ [1]{.bar};<br>rd ← PC[~ant~]{.ca .es}[~old~]{.en} + 4 | *jump and link register* | I     |
::::

:::: {.box .mul .ops}

## [RV32M: multiplicació i divisió]{.ca}[RV32M: multiplicación y división]{.es}[RV32M: multiplication and division]{.en}

| [Instrucció]{.ca}[Instrucción]{.es}[Instruction]{.en} | [Operació]{.ca}[Operación]{.es}[Operation]{.en} | [Nom]{.ca}[Nombre]{.es}[Name]{.en} | [Format]{.ca .en}[Formato]{.es} |
|:---|:-----|:---|:-:|
| `mul    rd, rs1, rs2` | rd ← (rs1 × rs2)\[31:0]                 | *multiply*                      | R     |
| `mulh   rd, rs1, rs2` | rd ← (rs1 × rs2)\[63:32] (ℤ)            | *multiply high*                 | R     |
| `mulhu  rd, rs1, rs2` | rd ← (rs1 × rs2)\[63:32] (ℕ)            | *multiply high unsig.*          | R     |
| `mulhsu rd, rs1, rs2` | rd ← (rs1 × rs2)\[63:32] (rs1 ℤ, rs2 ℕ) | *mult. high sig.-unsig.*        | R     |
| `div    rd, rs1, rs2` | rd ← rs1 ÷ rs2 (ℤ)                     | *divide*                        | R     |
| `rem    rd, rs1, rs2` | rd ← rs1 mod rs2 (ℤ)                   | *remainder*                     | R     |
::::

:::::
::::::

:::::: side
::::: col

:::: {.box .pseudo}

## [Pseudoinstruccions]{.ca}[Pseudoinstrucciones]{.es}[Pseudoinstructions]{.en}

### [Càrrega, còpia i aritmètica]{.ca}[Carga, copia y aritmética]{.es}[Load, copy and arithmetic]{.en}

| [Pseudoinstrucció]{.ca}[Pseudoinstrucción]{.es}[Pseudoinstruction]{.en} | [Operació]{.ca}[Operación]{.es}[Operation]{.en} | [Expansió]{.ca}[Expansión]{.es}[Expansion]{.en} |
|:---|:---|:-----|
| `li   rd, imm12` | rd ← imm12             | `addi  rd, zero, imm12`                                              |
| `li   rd, imm32` | rd ← imm32             | `lui   rd, hi_20(imm32)`<br>`addi  rd, rd, lo_12(imm32)`             |
| `la   rd, label` | rd ← \@label           | `auipc rd, hi_20(@label-PC)`<br>`addi  rd, rd, lo_12(@label-PC)` |
| `mv   rd, rs`    | rd ← rs                | `addi  rd, rs, 0`                                                    |
| `not  rd, rs`    | rd ← [rs]{.bar}        | `xori  rd, rs, -1`                                                   |
| `neg  rd, rs`    | rd ← −rs               | `sub   rd, zero, rs`                                                 |
| `seqz rd, rs`    | rd ← (rs == 0) ? 1 : 0 | `sltiu rd, rs, 1`                                                    |

- [`li`: si lo~12~ = 0, n'hi ha prou amb `lui`]{.ca}[`li`: si lo~12~ = 0, basta con `lui`]{.es}[`li`: if lo~12~ = 0, `lui` is enough]{.en}
- [`li`, `la` i `call`: si lo~12~[11] = 1, hi~20~ s'incrementa en 1]{.ca}[`li`, `la` y `call`: si lo~12~[11] = 1, hi~20~ se incrementa en 1]{.es}[`li`, `la` and `call`: if lo~12~[11] = 1, hi~20~ is incremented by 1]{.en}

### [Salts]{.ca}[Saltos]{.es}[Branches and jumps]{.en}

| [Pseudoinstrucció]{.ca}[Pseudoinstrucción]{.es}[Pseudoinstruction]{.en} | [Operació]{.ca}[Operación]{.es}[Operation]{.en} | [Expansió]{.ca}[Expansión]{.es}[Expansion]{.en} |
|:---|:---|:-----|
| `beqz rs, label`       | rs == 0 ? PC ← PC + SignExt(offset13)        | `beq   rs, zero, label`                                              |
| `bnez rs, label`       | rs != 0 ? PC ← PC + SignExt(offset13)        | `bne   rs, zero, label`                                              |
| `bgt  rs1, rs2, label` | rs1 > rs2 ? PC ← PC + SignExt(offset13) (ℤ)  | `blt   rs2, rs1, label`                                              |
| `ble  rs1, rs2, label` | rs1 <= rs2 ? PC ← PC + SignExt(offset13) (ℤ) | `bge   rs2, rs1, label`                                              |
| `j    label`           | PC ← PC + SignExt(offset21)                  | `jal   zero, label`                                                  |
| `jr   rs`              | PC ← rs                                      | `jalr  zero, 0(rs)`                                                  |
| `call label`           | ra ← PC + 8;<br>PC ← \@label                 | `auipc ra, hi_20(@label-PC)`<br>`jalr  ra, lo_12(@label-PC)(ra)` |
| `ret`                  | PC ← ra                                      | `jalr  zero, 0(ra)`                                                  |
::::

:::: {.box .ieee}

## [IEEE 754, precisió simple i doble]{.ca}[IEEE 754, precisión simple y doble]{.es}[IEEE 754, single and double precision]{.en}

### [Precisió simple (32 bits)]{.ca}[Precisión simple (32 bits)]{.es}[Single precision (32 bits)]{.en}

```{=html}
<table class="bits">
<tr><th></th><td colspan="32"></td><td colspan="2">31</td><td colspan="8">30–23</td><td colspan="23">22–0</td></tr>
<tr><th></th><td colspan="32"></td><td colspan="2" class="r">S</td><td colspan="8" class="a">E (8 bits)</td><td colspan="23" class="b">F (23 bits)</td></tr>
</table>
```

### [Precisió doble (64 bits)]{.ca}[Precisión doble (64 bits)]{.es}[Double precision (64 bits)]{.en}

```{=html}
<table class="bits">
<tr><th></th><td colspan="2">63</td><td colspan="11">62–52</td><td colspan="52">51–0</td></tr>
<tr><th></th><td colspan="2" class="r">S</td><td colspan="11" class="a">E (11 bits)</td><td colspan="52" class="b">F (52 bits)</td></tr>
</table>
```

### [Valors]{.ca}[Valores]{.es}[Values]{.en}

| [E simple]{.ca .es}[Single E]{.en} | [E doble]{.ca .es}[Double E]{.en} | F | [Valor]{.ca .es}[Value]{.en} |
|:---|:---|:---|:------|
| 0 | 0 | 0 | [Zero: ±0]{.ca}[Cero: ±0]{.es}[Zero: ±0]{.en} |
| 0 | 0 | ≠ 0 | [Subnormal: (−1)^S^ × 0,F × 2^1−bias^]{.ca .es}[Subnormal: (−1)^S^ × 0.F × 2^1−bias^]{.en} |
| [1 a 254]{.ca .es}[1 to 254]{.en} | [1 a 2046]{.ca .es}[1 to 2046]{.en} | [qualsevol]{.ca}[cualquiera]{.es}[any]{.en} | [Normalitzat: (−1)^S^ × 1,F × 2^E−bias^]{.ca}[Normalizado: (−1)^S^ × 1,F × 2^E−bias^]{.es}[Normalized: (−1)^S^ × 1.F × 2^E−bias^]{.en} |
| 255 | 2047 | 0 | [Infinit: ±∞]{.ca}[Infinito: ±∞]{.es}[Infinity: ±∞]{.en} |
| 255 | 2047 | ≠ 0 | NaN |

- [Biaix (*bias*): 127 en precisió simple, 1023 en precisió doble]{.ca}[Sesgo (*bias*): 127 en precisión simple, 1023 en precisión doble]{.es}[Bias: 127 in single precision, 1023 in double precision]{.en}
::::

:::::
::::: col

:::: {.box .fregs}

## [Registres de coma flotant]{.ca}[Registros de coma flotante]{.es}[Floating-point registers]{.en}

| ISA | ABI | [Propòsit]{.ca}[Propósito]{.es}[Purpose]{.en} | *Saver* |
|:---|:---|:------|:---|
| `f0`–`f7` | `ft0`–`ft7` | [Temporals]{.ca}[Temporales]{.es}[Temporaries]{.en} | Caller |
| `f8`–`f9` | `fs0`–`fs1` | [Segurs]{.ca}[Seguros]{.es}[Saved]{.en} | Callee |
| `f10`–`f11` | `fa0`–`fa1` | [Arguments / Valors de retorn]{.ca}[Argumentos / Valores de retorno]{.es}[Arguments / Return values]{.en} | Caller |
| `f12`–`f17` | `fa2`–`fa7` | [Arguments]{.ca}[Argumentos]{.es}[Arguments]{.en} | Caller |
| `f18`–`f27` | `fs2`–`fs11` | [Segurs]{.ca}[Seguros]{.es}[Saved]{.en} | Callee |
| `f28`–`f31` | `ft8`–`ft11` | [Temporals]{.ca}[Temporales]{.es}[Temporaries]{.en} | Caller |

- [**Registre "segur"** o **"preservat"** (*callee-saver*): la subrutina l'ha de preservar]{.ca}[**Registro "seguro"** o **"preservado"** (*callee-saver*): la subrutina lo debe preservar]{.es}[**"Saved"** or **"preserved" register** (*callee-saver*): the subroutine must preserve it]{.en}
- [**Registre "temporal"** (*caller-saver*): la subrutina pot modificar-lo]{.ca}[**Registro "temporal"** (*caller-saver*): la subrutina puede modificarlo]{.es}[**"Temporary" register** (*caller-saver*): the subroutine may modify it]{.en}
::::

:::: {.box .float .ops}

## [RV32F: coma flotant]{.ca}[RV32F: coma flotante]{.es}[RV32F: floating point]{.en}

| [Instrucció]{.ca}[Instrucción]{.es}[Instruction]{.en} | [Operació]{.ca}[Operación]{.es}[Operation]{.en} | [Nom]{.ca}[Nombre]{.es}[Name]{.en} | [Format]{.ca .en}[Formato]{.es} |
|:---|:-----|:---|:-:|
| `flw       rd, offset(rs1)`  | rd ← M~w~[rs1 + SignExt(offset)]  | *float load word*           | I     |
| `fsw       rs2, offset(rs1)` | M~w~[rs1 + SignExt(offset)] ← rs2 | *float store word*          | S     |
| `fadd.s    rd, rs1, rs2`     | rd ← rs1 + rs2                    | *float add*                 | R     |
| `fsub.s    rd, rs1, rs2`     | rd ← rs1 − rs2                    | *float subtract*            | R     |
| `fmul.s    rd, rs1, rs2`     | rd ← rs1 × rs2                    | *float multiply*            | R     |
| `flt.s     rd, rs1, rs2`     | rd ← (rs1 < rs2) ? 1 : 0          | *float less than*           | R     |
| `fcvt.s.w  rd, rs1` | rd ← (float) rs1 (ℤ) | [*enter → flotant*]{.ca}[*entero → flotante*]{.es}[*integer → float*]{.en} | R |
| `fcvt.s.wu rd, rs1` | rd ← (float) rs1 (ℕ) | [*natural → flotant*]{.ca}[*natural → flotante*]{.es}[*natural → float*]{.en} | R |
| `fcvt.w.s  rd, rs1, rtz` | rd ← (int) rs1 | [*flotant → enter*]{.ca}[*flotante → entero*]{.es}[*float → integer*]{.en} | R |
| `fcvt.wu.s rd, rs1, rtz` | rd ← (unsigned) rs1 | [*flotant → natural*]{.ca}[*flotante → natural*]{.es}[*float → natural*]{.en} | R |
| `fmv.s     rd, rs` | rd ← rs | pseudo: `fsgnj.s rd, rs, rs` | |

- [Són registres enters: rs1 a `flw`, `fsw` i `fcvt.s.*`; rd a `flt.s` i `fcvt.w*.s`]{.ca}[Son registros enteros: rs1 en `flw`, `fsw` y `fcvt.s.*`; rd en `flt.s` y `fcvt.w*.s`]{.es}[Integer registers: rs1 in `flw`, `fsw` and `fcvt.s.*`; rd in `flt.s` and `fcvt.w*.s`]{.en}
- [`rtz` trunca cap a zero, com la conversió de C; sense `rtz`, s'arrodoneix segons `frm` (per defecte, al més pròxim; empat, al parell)]{.ca}[`rtz` trunca hacia cero, como la conversión de C; sin `rtz`, se redondea según `frm` (por defecto, al más próximo; empate, al par)]{.es}[`rtz` truncates towards zero, like the C conversion; without `rtz`, rounding follows `frm` (by default, to nearest; ties to even)]{.en}
::::

:::: {.box .traps}

## [Excepcions i interrupcions]{.ca}[Excepciones e interrupciones]{.es}[Exceptions and interrupts]{.en}

### [Instruccions]{.ca}[Instrucciones]{.es}[Instructions]{.en}

| [Instrucció]{.ca}[Instrucción]{.es}[Instruction]{.en} | [Operació]{.ca}[Operación]{.es}[Operation]{.en} |
|:---|:------|
| `ecall` | [Crida al sistema: provoca una excepció]{.ca}[Llamada al sistema: provoca una excepción]{.es}[System call: raises an exception]{.en} |
| `mret` | [MIE ← MPIE; MPIE ← 1; mode ← MPP; MPP ← U; PC ← mepc]{.ca}[MIE ← MPIE; MPIE ← 1; modo ← MPP; MPP ← U; PC ← mepc]{.es}[MIE ← MPIE; MPIE ← 1; mode ← MPP; MPP ← U; PC ← mepc]{.en} |
| `csrrs      rd, csr, rs1` | rd ← csr; csr ← csr ∨ rs1                            |
| `csrr       rd, csr`      | rd ← csr (pseudo: `csrrs rd, csr, zero`)             |
| `csrw       csr, rs`      | csr ← rs (pseudo: `csrrw zero, csr, rs`)             |
| `sfence.vma rs1, rs2` | [Invalida les entrades del TLB (`zero` = totes)]{.ca}[Invalida las entradas del TLB (`zero` = todas)]{.es}[Invalidates TLB entries (`zero` = all)]{.en} |

### [Registres CSR]{.ca}[Registros CSR]{.es}[CSR registers]{.en}

| [Registre]{.ca}[Registro]{.es}[Register]{.en} | [Contingut]{.ca}[Contenido]{.es}[Contents]{.en} |
|:---|:------|
| `mstatus` | [Estat global: MIE (bit 3), MPIE (bit 7), MPP (bits 12:11)]{.ca}[Estado global: MIE (bit 3), MPIE (bit 7), MPP (bits 12:11)]{.es}[Global status: MIE (bit 3), MPIE (bit 7), MPP (bits 12:11)]{.en} |
| `mie` | [Màscares d'interrupció: MTIE (bit 7), MEIE (bit 11)]{.ca}[Máscaras de interrupción: MTIE (bit 7), MEIE (bit 11)]{.es}[Interrupt masks: MTIE (bit 7), MEIE (bit 11)]{.en} |
| `mip` | [Peticions pendents: MTIP (bit 7), MEIP (bit 11)]{.ca}[Peticiones pendientes: MTIP (bit 7), MEIP (bit 11)]{.es}[Pending requests: MTIP (bit 7), MEIP (bit 11)]{.en} |
| `mcause` | [Causa: bit 31 = 1 si és interrupció; bits 30:0, codi]{.ca}[Causa: bit 31 = 1 si es interrupción; bits 30:0, código]{.es}[Cause: bit 31 = 1 if interrupt; bits 30:0, code]{.en} |
| `mepc` | [Adreça de retorn]{.ca}[Dirección de retorno]{.es}[Return address]{.en} |
| `mtval` | [Informació addicional (p. ex. l'adreça que ha fallat)]{.ca}[Información adicional (p. ej. la dirección que ha fallado)]{.es}[Additional information (e.g. the faulting address)]{.en} |
| `mtvec` | [Adreça de l'RSE: BASE (bits 31:2), MODE (bits 1:0)]{.ca}[Dirección de la RSE: BASE (bits 31:2), MODE (bits 1:0)]{.es}[RSE (handler) address: BASE (bits 31:2), MODE (bits 1:0)]{.en} |

- [**MODE = 0, directe**: tot salta a BASE]{.ca}[**MODE = 0, directo**: todo salta a BASE]{.es}[**MODE = 0, direct**: everything jumps to BASE]{.en}
- [**MODE = 1, vectoritzat**: les interrupcions salten a BASE + 4 × causa]{.ca}[**MODE = 1, vectorizado**: las interrupciones saltan a BASE + 4 × causa]{.es}[**MODE = 1, vectored**: interrupts jump to BASE + 4 × cause]{.en}
::::

:::::
::::: col

:::: {.box .causes}

## [Codis de `mcause`]{.ca}[Códigos de `mcause`]{.es}[`mcause` codes]{.en}

| Bit 31 | [Codi]{.ca}[Código]{.es}[Code]{.en} | [Causa]{.ca .es}[Cause]{.en} |
|:-:|:-:|:------|
| 0 | 0 | [Instrucció mal alineada]{.ca}[Instrucción mal alineada]{.es}[Misaligned instruction]{.en} |
| 0 | 4 | [Lectura de dada mal alineada]{.ca}[Lectura de dato mal alineado]{.es}[Misaligned data load]{.en} |
| 0 | 6 | [Escriptura de dada mal alineada]{.ca}[Escritura de dato mal alineado]{.es}[Misaligned data store]{.en} |
| 0 | 8 | [Crida al sistema des del mode U (`ecall`)]{.ca}[Llamada al sistema desde el modo U (`ecall`)]{.es}[System call from U-mode (`ecall`)]{.en} |
| 0 | 13 | [Fallada de pàgina en lectura]{.ca}[Fallo de página en lectura]{.es}[Load page fault]{.en} |
| 0 | 15 | [Fallada de pàgina en escriptura]{.ca}[Fallo de página en escritura]{.es}[Store page fault]{.en} |
| 1 | 7 | [Interrupció de temporitzador en mode M]{.ca}[Interrupción de temporizador en modo M]{.es}[M-mode timer interrupt]{.en} |
| 1 | 11 | [Interrupció externa (E/S) en mode M]{.ca}[Interrupción externa (E/S) en modo M]{.es}[M-mode external (I/O) interrupt]{.en} |
::::

:::: {.box .rars}

## [Simulador RARS]{.ca .es}[RARS simulator]{.en}

### [Crides al sistema (`ecall`)]{.ca}[Llamadas al sistema (`ecall`)]{.es}[System calls (`ecall`)]{.en}

| `a7` | [Servei]{.ca}[Servicio]{.es}[Service]{.en} | [Argument]{.ca}[Argumento]{.es}[Argument]{.en} | [Retorn]{.ca}[Retorno]{.es}[Return]{.en} |
|:---|:---|:------|:---|
| `1` | print_int | [`a0` = enter]{.ca}[`a0` = entero]{.es}[`a0` = integer]{.en} | — |
| `4` | print_string | [`a0` = adreça de la cadena]{.ca}[`a0` = dirección de la cadena]{.es}[`a0` = string address]{.en} | — |
| `5` | read_int | — | [`a0` = enter]{.ca}[`a0` = entero]{.es}[`a0` = integer]{.en} |
| `93` | exit2 | [`a0` = codi de sortida]{.ca}[`a0` = código de salida]{.es}[`a0` = exit code]{.en} | — |

### [Directives]{.ca}[Directivas]{.es}[Directives]{.en}

| [Directiva]{.ca .es}[Directive]{.en} | [Descripció]{.ca}[Descripción]{.es}[Description]{.en} |
|:---|:------|
| `.data` / `.text` | [Comença el segment de dades / de codi]{.ca}[Empieza el segmento de datos / de código]{.es}[Starts the data / code segment]{.en} |
| `.globl label` | [Fa visible l'etiqueta des d'altres fitxers]{.ca}[Hace visible la etiqueta desde otros ficheros]{.es}[Makes the label visible from other files]{.en} |
| [`.eqv   nom, literal`]{.ca}[`.eqv   nombre, literal`]{.es}[`.eqv   name, literal`]{.en} | [Constant simbòlica]{.ca}[Constante simbólica]{.es}[Symbolic constant]{.en} |
| `.align k` | [Alinea l'element següent a 2^k^ bytes]{.ca}[Alinea el elemento siguiente a 2^k^ bytes]{.es}[Aligns the next item to 2^k^ bytes]{.en} |
| `.space n` | [Reserva n bytes]{.ca .es}[Reserves n bytes]{.en} |
| `.byte` / `.half` | [Valors de 8 / 16 bits]{.ca}[Valores de 8 / 16 bits]{.es}[8 / 16-bit values]{.en} |
| `.word` / `.dword` | [Valors de 32 / 64 bits]{.ca}[Valores de 32 / 64 bits]{.es}[32 / 64-bit values]{.en} |
| `.float` / `.double` | [Valors en coma flotant de 32 / 64 bits]{.ca}[Valores en coma flotante de 32 / 64 bits]{.es}[32 / 64-bit floating-point values]{.en} |
| [`.asciz "cadena"`]{.ca .es}[`.asciz "string"`]{.en} | [Cadena acabada amb el caràcter nul]{.ca}[Cadena acabada con el carácter nulo]{.es}[Null-terminated string]{.en} |

### [Mapa de memòria]{.ca}[Mapa de memoria]{.es}[Memory map]{.en}

| [Adreça]{.ca}[Dirección]{.es}[Address]{.en} | [Contingut]{.ca}[Contenido]{.es}[Contents]{.en} |
|:---|:------|
| `0x00400000` | [`.text`: codi]{.ca}[`.text`: código]{.es}[`.text`: code]{.en} |
| `0x10010000` | [`.data`: variables globals (32 i 64 bits)]{.ca}[`.data`: variables globales (32 y 64 bits)]{.es}[`.data`: global variables (32 and 64 bits)]{.en} |
| `0x7fffeffc` | [Valor inicial de `sp`; la pila creix cap a adreces baixes]{.ca}[Valor inicial de `sp`; la pila crece hacia direcciones bajas]{.es}[Initial value of `sp`; the stack grows towards lower addresses]{.en} |

### [Particularitats]{.ca}[Particularidades]{.es}[Particularities]{.en}

- [No avalua expressions: `.space 400`, no `.space 100*4`]{.ca}[No evalúa expresiones: `.space 400`, no `.space 100*4`]{.es}[It does not evaluate expressions: `.space 400`, not `.space 100*4`]{.en}
- [`.eqv` no admet expressions ni valors negatius]{.ca}[`.eqv` no admite expresiones ni valores negativos]{.es}[`.eqv` accepts neither expressions nor negative values]{.en}
- [`la rd, label+4` no existeix: cal usar `la` i després `addi`]{.ca}[`la rd, label+4` no existe: hay que usar `la` y después `addi`]{.es}[`la rd, label+4` does not exist: use `la`, then `addi`]{.en}
- [`.dword` només alinea a 4 bytes: cal posar `.align 3` davant]{.ca}[`.dword` solo alinea a 4 bytes: hay que poner `.align 3` delante]{.es}[`.dword` only aligns to 4 bytes: put `.align 3` before it]{.en}
- [`csrw` té els operands invertits: `csrw rs, csr`]{.ca}[`csrw` tiene los operandos invertidos: `csrw rs, csr`]{.es}[`csrw` takes its operands in reverse order: `csrw rs, csr`]{.en}
- [No té els CSR de mode M (`mepc`, `mcause`…)]{.ca}[No tiene los CSR de modo M (`mepc`, `mcause`…)]{.es}[It has no M-mode CSRs (`mepc`, `mcause`…)]{.en}
::::

:::::
::::::
