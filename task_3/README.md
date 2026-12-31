# task 3 - ml models on edge

- **Resources (5 topics in order):** [Google Sheet](https://docs.google.com/spreadsheets/d/140PG5owDNFGQ4AmcY6crcuR8JM9kqGJyxuKHDiTCbEE/edit?usp=sharing)

## Conceptual Exploration

- **Model:** Compact 1D/2D CNN (e.g., keyword-spotting or gesture classifier)
- **Approx. parameters:** ~50K–1M
- **Input:** Fixed-size sensor/image windows (short audio spectrogram frames, IMU readings, or low-res camera frames)
- **Output:** Class probabilities or discrete labels (e.g., wake word, gesture, fault state)

**Why it fits edge devices:**
- Mostly repeated local multiply-accumulate ops with predictable memory access.
- Inference uses fixed weights without storing gradients or optimizer states, keeping RAM usage low.
- Smaller weight footprint means fewer external memory fetches, cutting latency and energy per prediction.
- Runs locally without network round-trips, keeping latency consistent and raw sensor data on-device.
- Fits within tight thermal/power budgets without needing active cooling.
- Trade-off: lower capacity than giant cloud models, so it works best on narrow, well-scoped tasks.
