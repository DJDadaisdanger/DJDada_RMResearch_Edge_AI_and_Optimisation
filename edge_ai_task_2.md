# Edge AI - Task 2: Edge Hardware Fundamentals

## 1. Microcontroller vs. Single-Board Computer

| Feature | Microcontroller: ESP32-WROOM-32E | Single-Board Computer: Raspberry Pi 5 |
| :--- | :--- | :--- |
| **CPU Type** | Dual-core 32-bit Xtensa LX6, up to 240 MHz (ESP32-D0WD-V3 / D0WDR2-V3) | Quad-core 64-bit Arm Cortex-A76 at 2.4 GHz (VideoCore VII GPU) |
| **RAM Size** | 520 KB SRAM (448 KB ROM, 16 KB RTC SRAM; optional 2 MB PSRAM on R2) | 1 GB to 16 GB LPDDR4X-4267 SDRAM |
| **Power Supply** | 3.0 to 3.6 V DC (~10 µA deep sleep, bare chip; ~240 mA active Wi-Fi TX; higher on dev boards due to LEDs/regulators) | 5 V / 5 A USB-C PD (27 W official supply; ~2.5 to 3.5 W idle; ~7 to 10 W+ under heavy load) |
| **Typical Use Case** | Battery-powered sensor nodes, smart-home/IR control, data logging, motor/PWM control, threshold wakeups | Linux applications, camera pipelines, multi-sensor hubs, local dashboards, larger ML inference |

## 2. Key Architectural Differences

1. **Execution Model and Determinism:** The ESP32 runs bare-metal firmware or an RTOS directly on hardware, giving predictable, deterministic timing. The Raspberry Pi 5 runs 64-bit Linux, which supports multitasking and broader software tools, but does not offer strict microsecond-level timing guarantees.
2. **Memory and Storage:** The ESP32 has 520 KB of internal SRAM and 4 to 16 MB of SPI flash, so memory has to be managed carefully to avoid stack overflows. The Raspberry Pi 5 has gigabytes of LPDDR4X RAM and uses microSD or PCIe M.2 SSD storage for larger runtimes and models.
3. **Power Consumption:** A bare ESP32 draws ~10 µA in deep sleep and ~20 to 68 mA in modem/CPU sleep (depending on clock speed), which works well for duty-cycled battery setups. The Raspberry Pi 5 draws multiple watts even at idle (~2.5 to 3.5 W), so it typically needs wall power or large batteries along with active cooling under load.
4. **I/O and Interfacing:** The ESP32 connects directly to analog and digital sensors across up to 26 GPIOs (built-in ADC, DAC, touch, PWM, I2C, SPI, UART, I2S). The Raspberry Pi 5 has a 40-pin digital GPIO header with no built-in ADC, plus high-speed ports including Gigabit Ethernet, USB 3.0, dual MIPI camera/display lanes, and PCIe 2.0 x1.
5. **System Role:** Microcontrollers usually work as leaf nodes that read sensors and send short Wi-Fi or BLE packets. Single-board computers act as gateways or hubs that collect data streams, store files, and handle heavier compute tasks.

**In a nutshell:** Choose a **microcontroller** when cost, battery life, direct analog sensor wiring, or predictable real-time control matters most. Choose a **single-board computer** when Linux, high-bandwidth video/display I/O, gateway networking, or larger ML models are needed.

## 3. Sensors, Compute, and Power Relationship

- **Resource Constraints:** Edge hardware gives up compute headroom in exchange for lower cost, smaller size, lower heat output, and strict power limits. Going past RAM or current limits leads to crashes or brownouts rather than simple slowdowns.
- **Sensor to Compute to Power Coupling:** Higher polling rates, ADC conversions, camera resolution, wireless transmit bursts, and heavier models all raise current draw and heat. Total energy depends on average power multiplied by active time, which makes sleep modes (duty-cycling) and proper hardware sizing essential.
- **Real-Time vs. General-Purpose Scheduling:** Time-critical control loops (motor control, safety cutoffs) need deterministic scheduling via RTOS or bare metal. General-purpose operating systems focus on average throughput and running multiple tasks at once.
