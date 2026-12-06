# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | Sri Omesh R | **Reg. No.:** | 26007881 |
|---|---|---|---|
| **Date:** |14-11-2026| **Batch / Section:** |26ODJ153|

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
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

<img width="1208" height="498" alt="WhatsApp Image 2026-12-06 at 11 47 51 AM" src="https://github.com/user-attachments/assets/6121b521-fbb2-437e-89c7-5eb128c227ea" />


### B. Load regulation

<img width="1134" height="404" alt="WhatsApp Image 2026-12-06 at 11 44 19 AM" src="https://github.com/user-attachments/assets/e58a168f-939e-440f-adea-84296bddd906" />


## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="562" height="293" alt="WhatsApp Image 2026-12-06 at 11 32 59 AM" src="https://github.com/user-attachments/assets/d5c7cd3f-0225-43b6-ad9d-657f1bee38d9" />


### B. Load regulation – simulation

<img width="916" height="447" alt="WhatsApp Image 2026-12-06 at 11 34 36 AM" src="https://github.com/user-attachments/assets/b9e43eb1-5ff4-4cec-a75e-45384f251e89" />


## TABULATION

### A. Line regulation 
| <img width="1210" height="536" alt="WhatsApp Image 2026-12-06 at 11 47 51 AM (1)" src="https://github.com/user-attachments/assets/7488a212-a569-40a4-83c3-67df43f0d82b" />


### B. Load regulation 
<img width="1236" height="556" alt="WhatsApp Image 2026-12-06 at 11 44 37 AM" src="https://github.com/user-attachments/assets/dcc65922-9474-4b1b-a9ad-9701bfaea46f" />

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1210" height="582" alt="WhatsApp Image 2026-12-06 at 11 47 52 AM" src="https://github.com/user-attachments/assets/936771aa-70cd-49c5-9639-bc6e017c5737" />


### B. Load regulation (RL vs Vo)
<img width="1236" height="664" alt="WhatsApp Image 2026-12-06 at 11 49 32 AM" src="https://github.com/user-attachments/assets/35e788f7-1f03-440b-a8a6-4ad228a53f3a" />


## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
