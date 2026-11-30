# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:sai charan teja | | **Reg. No.:26006629| |
| **Date:30\11\2026| | **Batch / Section:3
## AIM
To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity 
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1280" height="1130" alt="image" src="https://github.com/user-attachments/assets/76a182c5-121a-4b30-a538-4c2c3183b594" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1166" height="541" alt="image" src="https://github.com/user-attachments/assets/25d0683a-8f37-4410-bcd1-71058d582ddd" />
<img width="1355" height="553" alt="image" src="https://github.com/user-attachments/assets/b218f164-41cd-4728-ae4d-6ab2b6a865ff" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1280" height="464" alt="image" src="https://github.com/user-attachments/assets/6e973b91-5600-4855-abef-b9c251a1a448" />
<img width="1280" height="505" alt="image" src="https://github.com/user-attachments/assets/6cef6e06-7e47-43d3-ad0d-1ae1e9c3caa1" />
**Figure 4:** Proteus simulation – load regulation

## TABULATION
<img width="1280" height="683" alt="image" src="https://github.com/user-attachments/assets/c0773ff0-fbf1-49c6-bda6-cba2fc3a0f56" />

### A. Line regulation (RL = 4.7k Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |

| 1 |4 | 3.28|
| 2 |6 |5.32 |
| 3 |8 |5.58 |
| 4 |10 |5.60 |
| 5 |12 |5.61 |
| 6 |14 |5.62 |
| 7 |16 |5.63 |
| 8 |18 |5.64 |

### B. Load regulation (Vin = 14V, constant; VNL = 5.64V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) 
| 1 |500 | 4.92|
| 2 |1k| |5.38 |
| 3 |2k| |5.55 |
| 4 |3k| |5.59 |
| 5 |4.7k|5.62 |
| 6 |6.8k|5.63 |
| 7 |10k |5.64 |
| 8 |15k |5.64 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs V
### B. Load regulation (RL vs Vo)
<img width="983" height="1280" alt="image" src="https://github.com/user-attachments/assets/095c7668-7486-47a9-ab99-2d06c3a755da" />


**Figure 6:** Load regulation characteristics

## RESULT
<img width="605" height="1280" alt="image" src="https://github.com/user-attachments/assets/9f5a4650-52ba-420d-9054-8588ae42fe0f" />

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
