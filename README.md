# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** | HEMAVARSHA T K | **Reg. No.:** | 26005666 |
|---|---|---|---|
| **Date:** | 4-12-2026 | **Batch / Section:** | |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1600" height="1121" alt="9fda454f-0a1c-458f-857f-efe09922d5e0" src="https://github.com/user-attachments/assets/06c1a1c4-bb63-4364-ba98-f1e0c36e98e4" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="1600" height="688" alt="e2b0140a-f87d-4b95-8d91-caa849385909" src="https://github.com/user-attachments/assets/2d65d450-c608-44f0-89e6-2bef3626ff90" />


**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="1600" height="942" alt="fa105434-1b2c-41d6-87bf-fb293839a541" src="https://github.com/user-attachments/assets/11d98c72-c267-49cb-a98a-42467b3a6882" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="1600" height="915" alt="38416601-f84b-42be-8345-7419fee9cebc" src="https://github.com/user-attachments/assets/f4365749-9185-4852-8ad6-eb58306ba7e3" />


**Figure 4:** Full wave bridge rectifier with filter

## TABULATION
## HALFWAVE RECTIFIER

<img width="1600" height="903" alt="12f7ef10-d413-4fe1-9000-5724616942b0" src="https://github.com/user-attachments/assets/a3f9ec7e-e921-425f-a8be-9e199defd9b9" />

## FULL RECTIFIER
<img width="1600" height="877" alt="126186fd-cc45-4524-b0a3-844012ca57bc" src="https://github.com/user-attachments/assets/ada80fa0-f911-4c49-89d5-f8c3b997d4d6" />



## SIMULATION
## Half wave rectifier without filter(Simulation)

<img width="568" height="265" alt="image" src="https://github.com/user-attachments/assets/c5275a4a-9c25-4fb6-9e79-8ed5d63b2746" />

**Figure 1: Half wave rectifier without filter

## Half wave rectifier with filter(Simulation)

<img width="568" height="317" alt="image" src="https://github.com/user-attachments/assets/0c6dcb50-cc46-4f7a-9658-55bac240744c" />

**Figure 2: Half wave rectifier with filter

## Full wave bridge rectifier without filter(Simulation)

<img width="567" height="307" alt="image" src="https://github.com/user-attachments/assets/593f7fd8-6479-466e-9013-48d004b0b5a1" />

**Figure 3: Full wave bridge rectifier without filter

## Full wave bridge rectifier with filter(Simulation)

<img width="568" height="336" alt="image" src="https://github.com/user-attachments/assets/96294053-0079-4431-8eea-7be2d7df1c93" />

**Figure 4: Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="575" height="280" alt="image" src="https://github.com/user-attachments/assets/7c4078fa-14d3-495a-b781-f997f14ed91e" />

**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="575" height="273" alt="image" src="https://github.com/user-attachments/assets/bd0d957d-9de4-4a07-9607-5a38ca3e9f6a" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="571" height="297" alt="image" src="https://github.com/user-attachments/assets/95fcffba-4acf-4e49-a8f4-ff0d36089958" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="571" height="305" alt="image" src="https://github.com/user-attachments/assets/9d688588-dd9d-483d-b189-4da8bcdd2fde" />


**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
