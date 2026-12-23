# 6-Bit CPU Architecture (Logisim-evolution)

A 6-bit Morris Mano-inspired basic computer circuit designed and simulated in **Logisim-evolution v5.0.0**.

## Overview

The circuit executes a compact 2-bit opcode, 4-bit address instruction set over a 16×6 RAM block (`RAM1`) with a hardwired control unit and automatic halt logic.

### Architecture Components
- **Registers:** `PC` (4-bit), `AR` (4-bit), `IR` (6-bit), `DR` (6-bit), `AC` (6-bit), `SC` (3-bit)
- **Memory:** `RAM1` — 16×6 async-read RAM (`addrWidth: 4`, `dataWidth: 6`)
- **Timing & Decoding:** 3-to-8 decoder for timing states (`T0–T4`) and 2-to-4 decoder for opcodes (`D0–D3`)
- **Datapath & Arithmetic:**
  - `IR` splitter into `OPCODE` (`IR[5:4]`) and `IR_ADDR` (`IR[3:0]`)
  - 3 adders: `PC + 1`, `SC + 1`, and `AC + DR` (6-bit ALU)
  - Multiplexers for `AR_IN` (`AR_SEL`), `AC_IN` (`ALU_ADD`), and `SC_IN` (`SC_CLR`)
- **Clock & Halt Control:** `HALT = (PC == 0x7) AND T0`, gating `CLK_RAW` to generate `CLK_SYS`

## Instruction Set

Each 6-bit instruction is encoded as `[OPCODE (2-bit) | ADDRESS (4-bit)]`:

| Opcode | Decoder | Instruction | Micro-operations | Active Control Signals |
| :--- | :---: | :--- | :--- | :--- |
| `00` | `D0` | `CLR` | `T3`: `AC ← 0`, `SC ← 0` | `AC_CLR`, `SC_CLR` |
| `01` | `D1` | `LOAD addr` | `T3`: `DR ← RAM[AR]` · `T4`: `AC ← DR`, `SC ← 0` | `DR_LD`, `AC_LD` (`ALU_ADD = 0`), `SC_CLR` |
| `10` | `D2` | `ADD addr` | `T3`: `DR ← RAM[AR]` · `T4`: `AC ← AC + DR`, `SC ← 0` | `DR_LD`, `ALU_ADD`, `AC_LD`, `SC_CLR` |
| `11` | `D3` | `STORE addr` | `T3`: `RAM[AR] ← AC`, `SC ← 0` | `RAM_WE`, `SC_CLR` |

Common fetch/decode steps for all instructions:
- `T0`: `AR ← PC` (`AR_LD`)
- `T1`: `IR ← RAM[AR]`, `PC ← PC + 1` (`IR_LD`, `PC_LD`)
- `T2`: `AR ← IR[3:0]` (`AR_SEL`, `AR_LD`)

## How to Run the Example Program (`5 + 9 = 14`)

1. Download **`6bitBilal.circ`** (click the file above and select **Download raw file**).
2. Open it with **Logisim-evolution v5.0.0**.
3. Since the `.circ` file does not embed pre-loaded memory data, load the following hex values into `RAM1` addresses `0x0–0x6`:

| Address | Hex Value | Description |
| :---: | :---: | :--- |
| `0x0` | `05` | Operand 1 (`5`) |
| `0x1` | `09` | Operand 2 (`9`) |
| `0x2` | `00` | Result cell (becomes `0e` = `14`) |
| `0x3` | `00` | `CLR` |
| `0x4` | `10` | `LOAD 0x0` |
| `0x5` | `21` | `ADD 0x1` |
| `0x6` | `32` | `STORE 0x2` |

4. Set **`PC` to `3`** and step the clock (`CLK`).
5. After 18 clock ticks, `RAM[0x2]` and `AC` will hold **`0e` (14)**, `PC` will reach **`7`**, and `HALT` will stop `CLK_SYS` automatically.

<!--
## Screenshots

### Step 1 (`Kare1`)
![Step 1](Kare1.png)

### Step 2 (`Kare2`)
![Step 2](Kare2.png)

### Step 3 (`Kare3`)
![Step 3](Kare3.png)

### Step 4 (`Kare4`)
![Step 4](Kare4.png)

### Final State (`Son`)
![Final State](Son.png)

-->
