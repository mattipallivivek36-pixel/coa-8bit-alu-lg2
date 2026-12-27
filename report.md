# COA Course Project Report: Logic-Gate 8-Bit Arithmetic Logic Unit (ALU)

**Learning Group:** LG-2  
**Simulator:** CircuitVerse (`circuitverse.org/simulator`)  
**Tabs:** `8-Bit ALU (LG-2)` (Single-Canvas Schematic) + `Full_Adder_1Bit` (5 Basic Logic Gates)  
**Group Members:**
- `M. Vivek` (`252U1R1150`) — `Full_Adder_1Bit` (`2 XOR, 2 AND, 1 OR`) & Ripple-Carry `FA0..FA7`
- `K. Dharma` (`252U1R1125`) — `Adder/Subtractor Unit` (`8 XOR` Gates for `B XOR OP[0]` + `Ovfl`)
- `M. Bhavitha` (`252U1R1144`) — `Logic Unit` (`AND, OR, XOR, NOT A` Gates + `4:1 MUX`)
- `K. Goutham` (`252U1R1119`) — `Shift Unit` (`<< 1`, `>> 1` + `2:1 MUX`) & `8:1 Multiplexer`
- `K. Sri Ista` (`252U1R1133`) — `Flag Unit` (`ZERO, CARRY, SIGN, OVERFLOW` + LEDs), Tests & Docs

---

## 1. Introduction & Problem Statement
The **Arithmetic Logic Unit (ALU)** is the computational core of every Central Processing Unit (CPU). This project implements a clean, single-canvas **Logic-Gate 8-Bit ALU** in CircuitVerse where all four functional sections (**Adder/Subtractor Unit**, **Logic Unit**, **Shift Unit**, and **Flag Unit**) and the central **8:1 Multiplexer** are directly visible and built from fundamental logic gates (`AND`, `OR`, `XOR`, `NOT`, `NOR`).

## 2. Operation Table (`OP[2:0]`)
| `OP[2:0]` | Operation | Formula | Hardware Path | Active Flags |
| :---: | :---: | :--- | :--- | :---: |
| `000` | ADD | `A + B` | `FA0..FA7` (`OP[0]=0`, `B XOR 0 = B`) → `MUX I0` | `Z, C, S, V` |
| `001` | SUB | `A + ~B + 1` | `FA0..FA7` (`OP[0]=1`, `B XOR 1 = ~B`, `Cin0=1`) → `MUX I1` | `Z, C, S, V` |
| `010` | AND | `A & B` | 8-bit `AndGate` → `Logic 4:1 MUX` → `MUX I2` | `Z, S` |
| `011` | OR | `A \| B` | 8-bit `OrGate` → `Logic 4:1 MUX` → `MUX I3` | `Z, S` |
| `100` | XOR | `A ^ B` | 8-bit `XorGate` → `Logic 4:1 MUX` → `MUX I4` | `Z, S` |
| `101` | NOT | `~A` | 8-bit `NotGate` → `Logic 4:1 MUX` → `MUX I5` | `Z, S` |
| `110` | LSL | `A << 1` | Splitter `[7,1]` + `0` at LSB → `Shift 2:1 MUX` → `MUX I6` | `Z, S` |
| `111` | LSR | `A >> 1` | Splitter `[1,7]` + `0` at MSB → `Shift 2:1 MUX` → `MUX I7` | `Z, S` |

## 3. How to Open in CircuitVerse
1. Go to [https://circuitverse.org/simulator](https://circuitverse.org/simulator).
2. Click **Project** → **Import File** and select `8bit_alu.cv`.
3. Every logic gate and flag LED is visible directly on the main `8-Bit ALU (LG-2)` canvas; click `Full_Adder_1Bit` to inspect the 5-gate 1-bit Full Adder (`2 XOR, 2 AND, 1 OR`).

## 4. Verified Test Cases (Observed Live in CircuitVerse)
*(Tested with `A = 20` (`00010100`), `B = 10` (`00001010`), 0 BitWidth & 0 Contention errors:)*

| Test # | `OP[2:0]` | `A` (Dec / Bin) | `B` (Dec / Bin) | Observed `RESULT` (Bin / Dec) | Flags (`Z, C, S, V`) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | `000` (ADD) | `20` (`00010100`) | `10` (`00001010`) | `00011110` (`30`) | `0, 0, 0, 0` |
| 2 | `001` (SUB) | `20` (`00010100`) | `10` (`00001010`) | `00001010` (`10`) | `0, 1, 0, 0` |
| 3 | `010` (AND) | `20` (`00010100`) | `10` (`00001010`) | `00000000` (`0`) | `1, 0, 0, 0` |
| 4 | `011` (OR) | `20` (`00010100`) | `10` (`00001010`) | `00011110` (`30`) | `0, 0, 0, 0` |
| 5 | `100` (XOR) | `20` (`00010100`) | `10` (`00001010`) | `00011110` (`30`) | `0, 0, 0, 0` |
| 6 | `101` (NOT) | `20` (`00010100`) | `--` | `11101011` (`~20`) | `0, 0, 1, 0` |
| 7 | `110` (LSL) | `20` (`00010100`) | `--` | `00101000` (`40`) | `0, 0, 0, 0` |
| 8 | `111` (LSR) | `20` (`00010100`) | `--` | `00001010` (`10`) | `0, 0, 0, 0` |

## 5. Viva Preparation (Quick Q&A)
- **Q: How is the 1-bit Full Adder (`FA`) built?**  
  **A:** From 5 logic gates inside `Full_Adder_1Bit`: `SUM = (A XOR B) XOR Cin` and `COUT = (A AND B) OR ((A XOR B) AND Cin)`.
- **Q: How does the Adder/Subtractor compute both `A+B` and `A-B` and detect Overflow (`Ovfl`)?**  
  **A:** `OP[0]` drives 8 `XOR` gates (`B XOR OP[0]`) and `FA0.Cin`. For `OP[0]=0`, it computes `A+B`; for `OP[0]=1`, it computes `A + ~B + 1`. Signed Overflow is simply `FA6.COUT XOR FA7.COUT` (`Cin_msb XOR Cout_msb`).
- **Q: How does the Flag Unit generate `ZERO`, `CARRY`, `SIGN`, and `OVERFLOW`?**  
  **A:** `ZERO` is an 8-input `NOR` over `RESULT[7:0]`; `SIGN` is `RESULT[7]`; `CARRY` is `Cout AND NOR(OP[1], OP[2])`; `OVERFLOW` is `Ovfl AND NOR(OP[1], OP[2])`.

![Logic-Gate 8-Bit ALU Live Simulation in CircuitVerse](alu_circuit_screenshot.png)
