# BCD Code Converters: 8421 to 2421, 5211 and Excess-3

Three combinational converters that translate the standard 8421 BCD code into other 4-bit decimal codes. For each one the design goes from truth table and Karnaugh-map minimisation to a gate-level circuit, verified in **Proteus** and built on a **Tinkercad** breadboard with DIP-switch inputs and LED outputs.

**Period:** October - December 2023 · **Tools:** Proteus, Tinkercad Circuits, 74-series logic ICs · **Team project (3 members)**

![8421 to 2421 on a Tinkercad breadboard](assets/8421-to-2421_tinkercad-breadboard.png)

## Demo videos
All videos: [Google Drive folder](https://drive.google.com/drive/folders/1HIHq9zt3j8PDgqu2q9yAE3ebCYTuilS5?usp=drive_link)

| Converter | Proteus simulation | Tinkercad breadboard |
|---|---|---|
| 8421 to 2421 | [Watch](https://drive.google.com/file/d/1JNTFKbC5SncNg8SEttYFtM2lNU-Ap4Km/view?usp=drive_link) | [Watch](https://drive.google.com/file/d/1SbNzZj6oHm0XB5RUAQYZCJW9hMe8xSC_/view?usp=drive_link) |
| 8421 to 5211 | [Watch](https://drive.google.com/file/d/1FN6hLtfDUgO0Nd9RyOYr--OR3f_s46Wm/view?usp=drive_link) | [Watch](https://drive.google.com/file/d/1JG2Cz3h0B31x-4bqwRwCw0AlXB2o1xIQ/view?usp=drive_link) |
| 8421 to Excess-3 | [Watch](https://drive.google.com/file/d/1N1n93lIMvweb3ZN4xwGPcE1PTOWa8DJM/view?usp=drive_link) | [Watch](https://drive.google.com/file/d/1ly_tts1CrdEG5LhZtqmiZPXmW4QX4IWq/view?usp=drive_link) |

## The three converters
Every converter takes a 4-bit 8421 BCD digit **A B C D** (A is the most significant bit) and produces a 4-bit code **W X Y Z**. Inputs `1010` to `1111` are not valid BCD digits, so they are treated as **don't-cares** in the K-maps, which gives simpler logic.

### Decimal code table
| Digit | 8421 (input) | 2421 | 5211 | Excess-3 |
|---|---|---|---|---|
| 0 | 0000 | 0000 | 0000 | 0011 |
| 1 | 0001 | 0001 | 0001 | 0100 |
| 2 | 0010 | 0010 | 0011 | 0101 |
| 3 | 0011 | 0011 | 0101 | 0110 |
| 4 | 0100 | 0100 | 0111 | 0111 |
| 5 | 0101 | 1011 | 1000 | 1000 |
| 6 | 0110 | 1100 | 1010 | 1001 |
| 7 | 0111 | 1101 | 1100 | 1010 |
| 8 | 1000 | 1110 | 1110 | 1011 |
| 9 | 1001 | 1111 | 1111 | 1100 |

### Minimised Boolean equations
(`'` means NOT, `+` is OR, juxtaposition is AND)

| Output | 8421 to 2421 | 8421 to 5211 | 8421 to Excess-3 |
|---|---|---|---|
| W | `A + BD + BC` | `A + B(C + D)` | `A + B(C + D)` |
| X | `A + BD' + BC` | `A + CD + BC'D'` | `B'C + B'D + BC'D'` |
| Y | `A + B'C + BC'D` | `A + D'(B + C)` | `CD + C'D'` |
| Z | `D` | `BC'D' + B'(C + D)` | `D'` |

### Code properties
- **2421 (Aiken code):** weights 2, 4, 2, 1. It is *self-complementary*: the code for digit 9-n is the bitwise complement of the code for n. Digits 0-4 match 8421, and digits 5-9 are the complements of 4-0.
- **5211:** weights 5, 2, 1, 1, a reflective code in which the code of a digit is the complement of the code of its 9's complement.
- **Excess-3 (Stibitz code):** the 8421 value plus 3 (`0011`). Also self-complementary, which simplifies decimal subtraction and arithmetic in hardware.

## Design flow
1. **Truth table** for each converter with don't-cares for the six unused inputs.
2. **K-map reduction** of each output to a minimal sum-of-products form.
3. **Gate-level circuit** from the equations (AND, OR, NOT, and XOR for Excess-3).
4. **Simulation** in Proteus, checking every digit 0-9.
5. **Hardware-style build** in Tinkercad: four DIP switches for the input bits, 74-series ICs, and LEDs on the outputs.

### 8421 to 2421
| Logic circuit | Proteus simulation |
|---|---|
| ![Logic circuit](assets/8421-to-2421_logic-circuit.png) | ![Proteus](assets/8421-to-2421_proteus-simulation.png) |

### 8421 to 5211
| Proteus simulation | Tinkercad breadboard |
|---|---|
| ![Proteus](assets/8421-to-5211_proteus-simulation.png) | ![Tinkercad](assets/8421-to-5211_tinkercad-breadboard.png) |

### 8421 to Excess-3
K-maps for the four outputs:

![Excess-3 K-maps](assets/8421-to-excess3_k-maps.png)

| Logic circuit | Proteus simulation |
|---|---|
| ![Logic circuit](assets/8421-to-excess3_logic-circuit.png) | ![Proteus](assets/8421-to-excess3_proteus-simulation.png) |

![Excess-3 Tinkercad breadboard](assets/8421-to-excess3_tinkercad-breadboard.png)

## Full design report
[docs/design-report.pdf](docs/design-report.pdf) has the background on each code, all truth tables and K-maps, the circuit diagrams and the simulation screenshots (30 pages).

## Repository layout
```
docs/design-report.pdf   Full design report
assets/                  Circuit diagrams, K-maps and simulation screenshots
```
Circuit files (Proteus and Tinkercad projects) are not included; the screenshots and videos show the circuits and their behaviour.

## License
MIT
