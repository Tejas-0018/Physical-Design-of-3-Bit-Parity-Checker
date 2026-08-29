# 3-Bit Parity Checker - VLSI Design

## 📖 Introduction
A parity checker is a simple error detection circuit widely used in digital systems and communication networks. It checks whether the number of 1’s in a given binary word is even or odd and generates a corresponding output. For a 3-bit data word, the parity checker ensures reliable data transfer by detecting single-bit errors. The design is based on XOR logic, as the XOR operation naturally produces a high output when an odd number of inputs are high. Implementing the parity checker in VLSI using CMOS technology allows for a compact design, low power consumption, and high reliability, making it highly suitable for practical applications in memory systems, processors, and communication devices.

## 🎯 Objective
The objective of this project is to design and implement a 3-bit parity checker using VLSI design techniques. The scope involves developing the Boolean logic, designing the circuit at the gate level, creating the schematic, stick diagram, and layout using Microwind, and verifying the functionality through simulation. The project also focuses on analyzing critical performance parameters such as rise time, fall time, and propagation delay to ensure the design is efficient and reliable for error detection applications.

## 🔬 Theory & Truth Table
Parity checking is one of the simplest methods of error detection in digital systems. It works by adding a parity bit to a binary word to indicate whether the number of 1’s is even or odd, a condition verified at the receiving end. For a 3-bit data word, the parity function is realized using XOR gates. 

**Boolean Expression for Even Parity:**  
$P = A \oplus B \oplus C$  
*(where A, B, and C are input bits)*

### Truth Table
| A | B | C | Parity Output (P) | Interpretation |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | Even number of 1’s (0) |
| 0 | 0 | 1 | 1 | Odd number of 1’s (1) |
| 0 | 1 | 0 | 1 | Odd number of 1’s (1) |
| 0 | 1 | 1 | 0 | Even number of 1’s (2) |
| 1 | 0 | 0 | 1 | Odd number of 1’s (1) |
| 1 | 0 | 1 | 0 | Even number of 1’s (2) |
| 1 | 1 | 0 | 0 | Even number of 1’s (2) |
| 1 | 1 | 1 | 1 | Odd number of 1’s (3) |

## 🛠️ Design Methodology
*   **Gate Level Design:** Realized using two cascaded XOR gates.
*   **Transistor Level Schematic:** Implemented with PMOS and NMOS transistors, all featuring a W/L ratio of 5.
*   **Euler’s Path:** The optimized transistor path computed is A-B-C-B-A-~B—C-~C-B-~C-~Y-Y.
*   **Stick Diagram & Layout:** Drafted and mapped out using Microwind softwa

## 📊 Simulation and Results
The functionality was verified using Microwind simulation tools.
*   **Rise Time:** 25ps
*   **Fall Time:** 27ps
*   **Propagation Delay:** 26ps

### Circuit Analysis
*   **Minimum Resistance & Low Output:** Occurs at input combinations (A, B, C): (1, 1, 0), (0, 1, 1), (1, 0, 1).
*   **Minimum Resistance & High Output:** Occurs at input combinations (A, B, C): (1, 0, 0), (0, 1, 0), (0, 0, 1).
*   **Worst-Case Path ($V_{OL}$):** For calculating the output low voltage of the circuit, the worst-case path with the highest resistance was considered at input combination (0, 0, 0).

## ✅ Advantages & ❌ Limitations
### Advantages:
*   Provides a simple and efficient error detection method.
*   Highly useful in memory and communication systems.

### Limitations:
*   Can only detect single-bit errors and cannot correct them.
*   Fails to detect errors if two bits change simultaneously.

## 📝 Conclusion
The 3-bit parity checker was successfully designed and implemented using VLSI design techniques. The simulation results strictly verified the theoretical truth table, ensuring correct functionality. With a compact layout and acceptable timing parameters, the design proves to be an efficient implementation for basic error detection in digital systems. This project demonstrates the overall effectiveness of CMOS-based implementation for reliable and low-power parity checking applications.

## 📚 References
*   Kang, S.-M., & Leblebici, Y. *CMOS Digital Integrated Circuits*.
