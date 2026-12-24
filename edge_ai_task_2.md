# Edge AI — Task 2: Edge Hardware Fundamentals

## Microcontroller vs. Single-Board Computer

| Feature | Microcontroller: ESP32-WROOM-32E | Single-Board Computer: Raspberry Pi 5 |
| :--- | :--- | :--- |
| **CPU Type** | Xtensa dual-core 32-bit LX6 microprocessor, up to 240 MHz (ESP32-D0WD-V3 / ESP32-D0WDR2-V3) | Broadcom BCM2712 quad-core 64-bit Arm Cortex-A76 CPU at 2.4 GHz (with VideoCore VII GPU) |
| **RAM Size** | 520 KB on-chip SRAM (plus 448 KB ROM, 16 KB RTC SRAM; optional 2 MB PSRAM on R2 variants) | 1 GB, 2 GB, 4 GB, 8 GB, or 16 GB LPDDR4X-4267 SDRAM |
| **Power Source** | 3.0–3.6 V DC supply (typical bare-chip deep-sleep draw ~10 µA with RTC timer/memory; ~240 mA active Wi-Fi TX; full dev boards draw milliamps in sleep due to regulators/LEDs) | 5 V / 5 A DC via USB-C with Power Delivery (official 27 W supply; typical board-level draw ~2.5–3.5 W idle and ~7–10 W+ under heavy load depending on setup) |
| **Typical Use Case** | Low-power sensor hubs, smart-home actuators/IR control, IoT data loggers, motor/PWM control, wake/threshold monitoring | Running a full OS (Raspberry Pi OS/Linux), local computer vision/cameras, multi-sensor aggregation, local dashboards/servers, heavier edge inference |

## 6 Comparison Points

1. **Compute vs. Determinism:** The ESP32-WROOM-32E runs bare-metal or RTOS firmware directly on two 32-bit cores up to 240 MHz, giving tight, predictable timing for reading sensors and driving actuators. The Raspberry Pi 5 runs a full 64-bit Linux OS on four 2.4 GHz Cortex-A76 cores, suited for heavier multitasking and video/AI workloads rather than strict microsecond-level timing.
2. **Memory Gap (KB vs. GB):** With 520 KB of internal SRAM (and 4–16 MB SPI flash for firmware), an ESP32 forces tight memory discipline where overflowing the stack crashes the device. A Raspberry Pi 5 offers 1–16 GB of LPDDR4X RAM plus microSD or PCIe M.2 SSD storage, enough for full runtimes, libraries, and larger models.
3. **Power & Battery Viability:** The ESP32 chip can enter deep sleep at ~10 µA (and ~20–31 mA / 30–68 mA CPU-only modem sleep depending on clock), making duty-cycled battery nodes practical on custom boards. The Raspberry Pi 5 generally sits at watts rather than milliwatts (~2.5–3.5 W idle), so it typically needs wall power or a large battery bank and cooling under sustained load.
4. **Built-in Peripherals & Signal Acquisition:** The ESP32 includes direct hardware peripherals like ADC, DAC, capacitive touch, PWM, motor PWM, IR, I2C, SPI, UART, and I2S on up to 26 GPIOs for wiring straight to analog/digital sensors. The Raspberry Pi 5 exposes a 40-pin digital GPIO header (no onboard ADC) plus high-bandwidth interfaces like Gigabit Ethernet, USB 3.0, dual 4-lane MIPI camera/display ports, and PCIe 2.0 x1.
5. **Network & Storage Roles:** An ESP32 works well as an endpoint leaf node (sampling readings and sending short Wi-Fi/BLE payloads). A Raspberry Pi 5 works well as a local gateway/hub that ingests streams from multiple sensors or cameras and hosts local storage/processing.
6. **Hardware Selection Rule:** Pick a **microcontroller** when cost, milliwatt/battery operation, direct sensor interfacing, or deterministic real-time control dominates. Pick a **single-board computer** when you need Linux, high-bandwidth cameras/displays, networking hubs, or memory-heavy edge ML models.

## Core Concepts (How Sensors, Compute & Power Connect)

- **Why Edge AI devices are resource-constrained:** Edge hardware trades raw compute and RAM for small size, low unit cost, minimal heat, and tight power budgets—so running out of SRAM or drawing too much current becomes a physical failure limit, not just a slowdown.
- **Sensor → Compute → Power link:** Higher sampling rates, analog-to-digital conversion, camera resolution, wireless transmission (e.g., Wi-Fi TX spikes), and heavier CPU inference all raise active power draw and heat. System energy over time depends on average power × active duration, which is why duty-cycling and matching the smallest capable processor to the sensor matter.
- **Real-time vs. general-purpose:** In edge control (motors, safety stops, sensor polling), missing a deadline matters even if average throughput looks fast; an RTOS or bare-metal MCU schedules urgent tasks deterministically, whereas a general-purpose OS optimizes overall throughput and multitasking.