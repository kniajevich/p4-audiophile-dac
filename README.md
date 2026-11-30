# ESP32-P4 Audiophile Network DAC & DSP Platform

Firmware for an audiophile network DAC and digital signal processing platform built around the dual-core RISC-V **ESP32-P4** (400 MHz, hardware single-precision FPU) paired with an **ESP32-C6** wireless co-processor (Wi-Fi 6 / BLE) and a **PCM5102A** DAC.

---

## 1. Hardware & Compute Architecture

* **Target MCU:** ESP32-P4 (dual-core RISC-V @ 400 MHz with hardware Single-Precision FPU).
* **Wireless Co-Processor:** ESP32-C6 (Wi-Fi 6 802.11ax / BLE radio module).
* **DAC:** Texas Instruments PCM5102A (I2S DMA interface, up to 32-bit / 384 kHz, built-in jitter attenuation).
* **Buffer Memory:** 32 MB external Hex-SPI/AXI PSRAM for high-throughput ring buffering.
* **Flash Storage:** Custom partition table for 16 MB Flash with dual OTA (A/B) slots and NVS.

---

## 2. Network Stack & Wireless Control

* **Direct SoftAP (Standalone Access Point):**
  * High-throughput Wi-Fi 6 link with **HT40 (40 MHz)** channel width (link rates up to 150–229 Mbps).
  * **WPA3-Personal (SAE)** security with Protected Management Frames (PMF).
  * Dedicated static gateway at `http://192.168.4.1`.
* **Intelligent Auto-Fallback:**
  * On boot, attempts to connect to saved home Wi-Fi credentials (5-second timeout).
  * Automatically falls back to its own WPA3 Direct SoftAP if no home router is reachable or when operating standalone.
* **Dual-Band Wi-Fi Provisioning:**
  * Stores upstream Wi-Fi credentials in NVS Flash via the web UI.
  * Allows live reconfiguration of the device's own SoftAP SSID and WPA3 password from the browser.
* **Network Renderer:**
  * UPnP/DLNA support for direct Bit-Perfect streaming from BubbleUPnP, USB Audio Player PRO (UAPP), Audirvana, and mConnect.
  * Service discovery via mDNS and SSDP.

---

## 3. Audio Path & Decoding

* **32 MB PSRAM Ring Buffer:** Absorbs network jitter and transient Wi-Fi packet drops without dropouts.
* **DSD Decimation Engine:** Real-time native decimation of DSD64 and DSD128 bitstreams into 32-bit PCM.
* **Integer I2S DMA Output:** Continuous hardware sample transfer to the DAC with minimal CPU overhead.

---

## 4. DSP Engine & Faust Processing

### Faust 12AX7 Triode Saturation
* Physical model of an asymmetric triode transfer characteristic generating even ($H_2$) and odd ($H_3$) harmonics.
* **Pade [3/2] Fast Approximation:** Replaces library `std::tanh` calls with a rational Pade approximation clamped to $[-3.0, +3.0]$, reducing FPU load by ~85%.
* **k-Rate / a-Rate Separation:** Moves normalization denominators, filter constants, and smoothing factors out of the per-sample loop to the DMA block boundary.

### Audio Path Protection
* **15 Hz DC-Blocker:** Emulates an interstage coupling capacitor to remove DC offset and prevent speaker cone displacement.
* **Safe Dynamic Swing Normalization:** Prevents digital clipping (0 dBFS overflow) in the PCM5102A across `Drive` and `Grid Bias` settings.
* **Anti-Comb Dry/Wet:** Phase-coherent blending of dry and wet signals without high-frequency comb filtering.
* **Zipper-Noise Elimination:** Parameter smoothing (`~25 ms`) prevents clicks and stepping artifacts during live adjustments.

### $\Phi$-Equalizer (4-Band Fibonacci Mastering EQ)
Parametric EQ on an irrational Fibonacci frequency grid with golden-ratio quality factor **$Q = 1/\phi \approx 0.618$** (implemented as Direct Form II Transposed biquads):

| Band | Fibonacci Index | Center Frequency ($f_0$) | Acoustic Role | Quality Factor ($Q$) |
| :--- | :--- | :--- | :--- | :--- |
| **Sub-Bass** | $F_{10}$ | **55 Hz** | Deep low end without boom or headroom loss | $1/\phi \approx 0.618$ |
| **Warmth / Body** | $F_{14}$ | **377 Hz** | Low-mid density, reducing boxiness | $1/\phi \approx 0.618$ |
| **Presence** | $F_{18}$ | **2584 Hz** | Vocal and string articulation in the high-sensitivity band | $1/\phi \approx 0.618$ |
| **Air / Brilliance** | $F_{20}$ | **6765 Hz** | Openness and overtones without harshness | $1/\phi \approx 0.618$ |

### ViPER Engine
* Multi-band dynamic bass, harmonic exciter, and partitioned FFT convolver (Overlap-Add) for room and speaker IRS impulse responses.

---

## 5. Web Interface (DAC Console)

* **UI:** Matte-black High-End hardware aesthetic with warm tube glow accents and rotary controls.
* **Live REST API:** Real-time control of volume, saturation (`Drive`, `Bias`, `Dry/Wet`), $\Phi$-EQ bands, and convolver without page reloads.
* **Radio Management:** Separate panels for configuring the standalone SoftAP (SSID / WPA3 Pass) and upstream Wi-Fi client credentials.
* **File Manager & OTA:** Upload `.irs` / `.wav` impulse files to SD storage and perform browser-based over-the-air firmware updates.

---

## 6. Build & Release Pipeline (CI/CD)

Builds run automatically inside an `espressif/idf` container via **GitHub Actions** when a `v*` git tag is pushed. Compiled firmware binaries (`p4-audiophile-dac.bin`, `bootloader.bin`, `partition-table.bin`, `flasher_args.json`) are attached to the corresponding GitHub Release.
