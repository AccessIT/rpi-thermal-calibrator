# RPi Thermal Calibrator

A long-running, multi-channel NTC thermistor calibrator and batch characterization tool for Raspberry Pi.

This project is deliberately written as a **teaching example** for cross-architecture embedded Rust development, rather than the shortest possible solution for one specific board.

## Required Hardware

To run this project you will need the following:

### Core Components
- **Raspberry Pi** — Any model with I²C support (Pi 3, 4, 5, or Zero 2 W recommended)
- **ADS1115** — 16-bit 4-channel I2C ADC breakout (e.g. Adafruit or generic)
- **3× NTC Thermistors** (example values used in this project):
  - 2× 10 kΩ NTC (B-value 3950)
  - 1× 4.7 kΩ NTC (B-value 3950)
- **Fixed Resistors** for voltage dividers (measured values used in this example):
  - 2× ~10 kΩ (for the 10 kΩ NTCs)
  - 1× ~4.7 kΩ (for the 4.7 kΩ NTC)
- **BMP180** or **BMP280** — I2C temperature (and pressure) sensor for reference

### Supporting Hardware
- Breadboard + jumper wires
- 3.3V or 5V power rail (the code supports both via live Vcc measurement)
- I2C pull-up resistors (usually 4.7 kΩ) if your breakout boards do not include them

### Recommended (for best results)
- Digital multimeter — to measure the **exact** resistance of your fixed resistors (the code uses real measured values in `NTC_CONFIGS`)
- Stable, clean power supply (USB power can be noisy)

Exact resistor and NTC values used in the reference implementation are defined in `src/main.rs` in the `NTC_CONFIGS` constant array.

## Features

- **Statistical logging** — Collects multiple fast samples per channel every 10 seconds and logs mean, sample standard deviation, min, and max.
- **Live ratiometric correction** — Continuously monitors supply voltage (Vcc) for accurate NTC resistance calculations.
- **Robust operation** — Two-layer resilience:
  - Fast retries for transient I2C errors
  - Rate-limited persistent failure handling with sentinel values (one dead sensor never kills the logger)
- **Outlier detection** — Uses an exponentially weighted moving average (EWMA) to track "normal" delta between each NTC and the BMP180 reference. Sudden jumps are logged to a separate `failed` file with loud console alerts.
- **Dual logging**:
  - `RPi_thermal_log.csv` — Clean, long-term statistical data
  - `RPi_thermal_failed.csv` — Interesting events (persistent failures + statistical outliers)
- **Portable design** — Built on `embedded-hal` traits via `linux_embedded_hal`. The core logic is intended to be easy to port to bare-metal targets (STM32, RP2040, etc.).

### Wiring Diagram

```mermaid
graph TD
    Pi["Raspberry Pi<br/>I²C + 3.3V/5V"] --> ADS[ADS1115]
    Pi --> BMP[BMP180 / BMP280]

    subgraph "Voltage Dividers"
        direction LR
        Vcc[Supply] --> R0["R_fixed ~10k"] --> J0["Junction"] --> NTC0["NTC 10k (B3950)"] --> GND
        J0 --> A0[A0]

        Vcc --> R1["R_fixed ~4.7k"] --> J1["Junction"] --> NTC1["NTC 4.7k (B3950)"] --> GND
        J1 --> A1[A1]

        Vcc --> R2["R_fixed ~10k"] --> J2["Junction"] --> NTC2["NTC 10k (B3950)"] --> GND
        J2 --> A2[A2]
    end

    Supply[Measured Supply Rail] --> Divider[Divider] --> A3[A3 - Vcc Monitor]
```

**Notes on the actual board:**

- Channels 0 and 2 use ~10 kΩ fixed resistors with 10 kΩ NTCs (B3950).
- Channel 1 uses a lower-value divider (~4.7 kΩ) for different sensitivity.
- A3 continuously measures the supply rail for ratiometric calculations.
- The BMP180 shares the same I²C bus as the ADS1115.

## Key Design Highlights (Educational Value)

This codebase demonstrates several patterns useful when moving between Linux userspace and true embedded environments:

- Heavy use of **structs** (`Stats`, `NtcChannel`, `DeltaModel`) instead of tuples and parallel arrays
- Clear separation of **platform constants**, **tuning parameters**, and **board-specific calibration data**
- Online / incremental statistics without large memory buffers
- Graceful degradation and rate-limited error reporting for long-running daemons
- Ratiometric measurement technique

## How It Works

The program runs a simple but robust outer loop that executes approximately every 10 seconds. Inside each cycle it performs the following steps:

### 1. Multi-Sample Acquisition (Inner Burst)

For each sensor the code takes multiple fast readings instead of trusting a single conversion:

- **ADS1115 channels** (NTCs + Vcc): Configured for 860 SPS. After changing the PGA range, it waits a few milliseconds for settling and **discards the first sample** (a well-known ADS1x1x gotcha). It then captures `SAMPLES_PER_REPORT` (default 8) readings.
- **BMP180**: Takes `BMP_SAMPLES` (default 3) readings at Ultra High Resolution.

This burst approach allows the program to compute real statistical measures (mean, standard deviation, min, max) rather than reporting instantaneous values.

### 2. Ratiometric Resistance Calculation

For each NTC:

1. Measure the voltage across the NTC using the ADS1115.
2. Simultaneously measure the actual supply voltage on channel A3.
3. Calculate NTC resistance using the live Vcc value:

   ```
   R_ntc = R_fixed * V_ntc / (Vcc - V_ntc)
   ```

   This technique makes the temperature reading largely independent of supply voltage variations — a very important pattern in real embedded sensor work.

### 3. Temperature Conversion

Resistance is converted to temperature using the classic β-parameter (B-value) equation:

```
T(°C) = 1 / (1/T0 + ln(R/R0)/B) - 273.15
```

Each channel has its own measured `R_fixed`, nominal resistance, and B-value stored in the `NTC_CONFIGS` constant array.

### 4. Statistical Aggregation

For every channel the burst of temperatures is reduced to four values:

- `mean`
- `std` (sample standard deviation)
- `min`
- `max`

These four numbers are what get written to the logs.

### 5. Reference Comparison & Outlier Detection

The code maintains a lightweight model of the "normal" temperature delta between each NTC and the BMP180 reference using an Exponentially Weighted Moving Average (EWMA).

On every cycle:

- If the current delta deviates from the expected value by more than `OUTLIER_DELTA_THRESHOLD` (default 1.5 °C), it is treated as a **sudden jump**.
- The event is printed loudly to the console and written to the `failed` log.
- **Critically**, outlier data is **never** used to update the EWMA baseline.

### 6. Two-Layer Resilience

The system has two independent layers of protection:

- **Fast transient recovery**: Every I²C operation (set PGA, read ADC, read BMP) is wrapped in a retry loop with short backoff.
- **Persistent failure handling**: A `SensorHealth` tracker per channel counts consecutive failures. After a configurable number of failures it begins rate-limiting the error messages (so a dead sensor doesn't spam the logs forever) and substitutes sentinel values (`-999.9`) so the CSV format remains consistent.

### 7. Dual Logging

- **Main log** (`RPi_thermal_log.csv`): Receives a clean row every cycle.
- **Failed log** (`RPi_thermal_failed.csv`): Only receives rows that were either persistent failures or statistical outliers. This file is gold for later analysis.

## Building

```bash
cargo build --release
```

The release profile is tuned for size (`opt-level = "z"`, LTO, strip).

## Running

```bash
./target/release/RPi_thermal_calibrator
```

The program will:
- Open `/dev/i2c-1`
- Initialize the ADS1115 (860 SPS) and BMP180 (Ultra High Resolution)
- Log statistics every 10 seconds to CSV files in `/home/pi/`

## Output

### Main Log (`RPi_thermal_log.csv`)
Clean statistical data for long-term analysis.

### Failed / Outlier Log (`RPi_thermal_failed.csv`)
Contains rows where either:
- A sensor entered persistent failure (with sentinels), or
- A channel showed a statistically significant sudden jump vs the reference

This file is extremely useful for later review of interesting events.

## Configuration

Most behavior is controlled by named constants at the top of `src/main.rs`:

- `SAMPLES_PER_REPORT`
- `OUTLIER_DELTA_THRESHOLD`
- `DELTA_EWMA_ALPHA`
- `POLL_INTERVAL_SECS`
- `FAILURE_REPORT_INTERVAL`
- etc.

Sensor calibration data lives in the `NTC_CONFIGS` constant array.

## Philosophy

This is **not** a minimal "just make it work" script. It is intentionally verbose and well-structured so that the patterns remain useful when the same algorithms are later moved to `no_std` + RTOS or bare-metal environments.

## License

MIT

---

**Note**: The `.vscode/` folder contains a powerful set of tasks for formatting, linting, safe committing, version bumping, and releasing. Many of the tasks assume a Windows development machine talking to a Raspberry Pi.