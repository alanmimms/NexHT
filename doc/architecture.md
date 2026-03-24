# Project NexRig: High-Performance SDR Handheld Transceiver

This document outlines the technical requirements and system
architecture for a high-performance, software-defined handheld
transceiver (HT) covering the **2m (144 MHz)** and **70cm (432 MHz)**
amateur bands, including **108–137 MHz Aircraft Band** receive
capability.

---

## 1. Primary Hardware Requirements

### 1.1 Core Processing & Memory
* **Main MCU:** **STM32N647A0** (Cortex-M55 @ 800MHz).
    * Handles DSP chain (decimation, filtering, AGC, demodulation).
    * Utilizes integrated **Neo-Chrom GPU** for UI acceleration.
    * Drives **NPU** for future AI-enhanced noise reduction/voice
      processing.
* **External Memory:** **Hexadeca-SPI PSRAM** (e.g., APS51216N).
    * Provides high-bandwidth (1.6 GB/s) storage for framebuffers and
      DSP/AI weights.
* **System Controller:** **STM32L4** or **STM32G0**.
    * Manages ultra-low power standby, capacitive touch sensing (via
      hardware TSC on L4), and the NexBus master protocol.

### 1.2 Display & User Interface
* **Primary Display:** 4.0-inch Square (**720x720**) or HVGA
  (**320x480**) Color LCD.
    * Interface: **MIPI-DSI** (preferred for 720x720) or Parallel/SPI
      (for 320x480).
    * Integrated Capacitive Touch Panel (CTP).
* **Secondary Display:** Small SPI OLED for persistent
  frequency/status during standby.
* **UI Philosophy:** "Early Smartphone" aesthetic—clear icons, menus,
  and real-time waterfall/spectrum displays.

### 1.3 RF Front-End (2m Path)
* **LNA:** **SAV-541+** pHEMT (approx. 18dB gain).
* **Pre-selector:** 3rd-order Bandpass Filter (BPF).
    * Inductors: **Coilcraft 0906-series Microsprings** (Air-core,
      Acrylic jacketed, $Q \ge 100$).
    * Target Insertion Loss: **5dB**.
* **Switching:** High-isolation RF switches (e.g., PE4250/AS183)
  controlled via distributed nodes.

---

## 2. System Architecture: NexBus

The **NexBus** is a custom single-wire, multidrop control protocol
designed to minimize $di/dt$ noise and simplify board routing.

* **Architecture:** Single Host (**STM32N6**) with multiple Target
  Nodes (**STM32C011** or similar).
* **Signaling:** Pulse-width based (Mode A) and UART-based (Mode B)
  for firmware updates.
* **Bi-directionality (Mode C):** Supports telemetry readback (battery
  voltage, thermals, touch events) via a "Bus Turnaround" window.
* **Zonal Control:** Small $0.25 C011 nodes placed physically near RF
  switches and bias circuits to eliminate long, noisy control traces.

---

## 3. Power Management

| State | Subsystems Active | Estimated Power |
| :--- | :--- | :--- |
| **Squelched RX** | STM32N6 (DSP), PSRAM, AK5572 ADC, LNA, OLED | **~530 mW** |
| **Standby** | STM32L4 (Sensing), NexBus, Secondary OLED | **< 10 mW** |
| **Transmit** | STM32N6, FPGA, DAC, Power Amplifier | **TBD (Target 5W RF)** |

* **Possible Efficiency Strategy:** Use of a tracking DC-DC converter (Envelope
  Tracking) or eventual EER (Envelope Elimination and Restoration) to
  maintain PA efficiency across AM/SSB modes.

---

## 4. Supported Modes & Signaling

* **Analog:** FM (Wide/Narrow), AM (Airband RX, Vintage TX), SSB, CW.
* **Digital Data:** FT8, JS8Call, APRS (1200-baud AFSK).
* **Digital Voice:** D-STAR, C4FM, DMR (Software-defined codecs).
* **Key Feature:** Real-time Waterfall/Scope display with
  touch-to-tune capability.

---

## 5. PCB & Mechanical Constraints

* **Stackup:** **6-Layer HDI** (High-Density Interconnect).
* **BGA Fanout:** STM32N6 (223-pin, 0.5mm pitch) requires **Via-In-Pad
  (VIPPO)** and laser microvias.
* **Decoupling:** 0201/0402 capacitors mounted on the bottom side
  directly under BGA power/ground pins.
* **Signal Integrity:** 100$\Omega$ differential impedance for
  MIPI-DSI and matched lengths for XSPI PSRAM.
* **RF Layout:** Ground plane relief (Faraday cutouts) under high-Q
  Microspring inductors to preserve $Q$ and center frequency.

---

### Next Steps
Would you like me to generate the generalized C++ class structure for
the **NexBus Telemetry Readback** (Mode C) to handle sensor data from
the STM32C011 targets?
