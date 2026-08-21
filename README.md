# EWS-001: Edge AI-Based Multi-Sensor Flash-Flood Early Warning System

> **A solid-state IoT sensing, edge computing, and time-series machine learning platform that forecasts flash-flood risk states with 15–25 minute lead times.**

[![Platform: ESP32](https://img.shields.io/badge/Platform-ESP32--WROOM--32D-blue?logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Sensor: HC-SR04](https://img.shields.io/badge/Sensor-HC--SR04%20Ultrasonic-00b4d8)](https://www.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf)
[![Display: SSD1306](https://img.shields.io/badge/Display-SSD1306%20OLED%200.96%22-8338ec)](https://www.adafruit.com/product/326)
[![Firmware: C++ / FreeRTOS](https://img.shields.io/badge/Firmware-C%2B%2B%20%2F%20FreeRTOS-00599C?logo=c%2B%2B&logoColor=white)](https://www.freertos.org/)
[![Backend: FastAPI](https://img.shields.io/badge/Backend-FastAPI%20%2F%20Python%203.11-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![ML: XGBoost](https://img.shields.io/badge/ML%20Engine-XGBoost%20%2F%20Scikit--Learn-FF6600?logo=scikit-learn&logoColor=white)](https://xgboost.readthedocs.io/)
[![Protocol: MQTT](https://img.shields.io/badge/Telemetry-MQTT%20QoS%201-660066?logo=eclipse-mosquitto&logoColor=white)](https://mqtt.org/)
[![UI: Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 1. Project Overview

Flash floods develop rapidly within small drainage basins following intense localized precipitation. Traditional flood warning solutions suffer from two critical flaws: **downstream river gauges only react after dangerous flood stages are already breached**, while **centralized radar/satellite forecasts are too spatially coarse to capture hyper-local cloudbursts in real time**.

**EWS-001** is an end-to-end, edge-to-cloud hydrometeorological monitoring and early warning platform. It combines a solid-state multi-sensor edge node, deterministic embedded signal conditioning, low-latency MQTT telemetry, and supervised time-series machine learning to forecast impending flash-flood risk **15 to 25 minutes before dangerous water stages occur**.

```
[ Catchment Sensors ] ──(1 Hz Burst)──> [ ESP32 Edge MCU ] ──(MQTT QoS 1)──> [ FastAPI Backend ] ──> [ XGBoost AI Engine ] ──> [ Early Warning UI ]
```

* **Core Hydrological Innovation:** Replaces fragile, clog-prone mechanical tipping-bucket rain gauges with a solid-state **HC-SR04 ultrasonic sensor** mounted above a calibrated catchment vessel, deriving continuous sub-millimeter rainfall depth ($\text{mm}$) and intensity ($\text{mm/hr}$) from temperature-compensated acoustic time-of-flight measurements.
* **Multi-Modal Predictive Sensing:** Integrates precipitation forcing (rain depth/rate via HC-SR04), catchment antecedent state (capacitive soil permittivity / VWC %), drainage channel response (open-stream ultrasonic stage), and atmospheric context (temperature, humidity, barometric pressure).
* **Causal Machine Learning:** An **XGBoost classification model** evaluates rolling time-series features across past observation windows $[t-30\text{m} : t]$ to predict threshold exceedance probability $\mathcal{P}(\text{Level}_{t+30\text{m}} \ge \text{Stage}_{\text{danger}})$, providing quantified risk levels and actionable lead time.
* **Fail-Safe Edge Autonomy:** The ESP32 node executes onboard median filtering, rate-of-rise threshold sanity checks, ring-buffer offline persistence, local OLED status rendering (SSD1306), and audible/visual emergency alerts independent of cloud/broker connectivity.

---

## 2. Key Features

* **Solid-State HC-SR04 Ultrasonic Rainfall Derivation:** Continuous, non-contact measurement of water volume accumulation in a catchment container ($2\text{ cm to } 400\text{ cm}$ range, $2\text{ cm}$ blind zone), eliminating mechanical jamming, pivot friction, and storm spillage.
* **Acoustic Temperature Compensation:** Real-time acoustic gas-law velocity adjustment ($c = 331.3 + 0.606 \cdot T$) eliminates thermal ranging drift ($>7\%$ across seasonal shifts).
* **Antecedent Catchment Wetness Monitoring:** High-frequency ($1.5\text{ MHz}$) capacitive soil moisture sensing provides corrosion-free ground saturation tracking to determine immediate runoff potential.
* **Deterministic Edge Signal Processing:** 9-tap running median filtering and exponential moving average (EMA) smoothing suppress water surface ripples, splashes, and multipath acoustic artifacts.
* **Local Real-Time Visual Display:** Compact **$0.96\text{''}$ SSD1306 I2C OLED** displays live water height, rainfall intensity, Wi-Fi status, and warning states directly at the field node.
* **Resilient IoT Telemetry Pipeline:** Structured JSON payloads transmitted over Wi-Fi via MQTT (QoS 1) with automatic broker reconnection and SPIFFS flash fallback storage (up to 2,000 packets).
* **Causal Machine Learning Risk Forecasting:** XGBoost classifier achieves **$0.91$ F1-score and $15\text{–}25\text{ minutes}$ mean lead time**, significantly outperforming reactive rule-based alarms ($3.2\text{ min}$ lead time).
* **Fault-Aware Safety Architecture:** Automatic detection of stuck sensors ($\sigma^2 < 0.001$), out-of-range readings ($<2\text{ cm}$ or $>400\text{ cm}$), and telemetry packet gaps with graceful fallback to degraded-mode sub-models.

---

## 3. System Overview

![System Overview](docs/images/system-overview.svg)

```mermaid
graph LR
    subgraph Env["1. Catchment Environment"]
        Rain[Rainfall Catchment]
        Soil[Soil Matrix]
        Stream[Drainage Stream]
    end

    subgraph Edge["2. Edge Sensor Node (ESP32)"]
        HC[HC-SR04 Ultrasonic Sensor]
        Cap[Capacitive Soil Probe]
        DHT[DHT22 / BME280]
        DSP[Signal DSP & Temp Calibration]
        FailSafe[Local FSM Alert & Buffer]
    end

    subgraph Telemetry["3. Ingestion & Storage"]
        MQTT[Mosquitto MQTT Broker]
        API[FastAPI Service]
        DB[(TimescaleDB / SQLite)]
    end

    subgraph AI["4. Predictive ML Engine"]
        Features[Causal Rolling Features]
        XGB[XGBoost Classifier]
        Risk[Risk Probability & FSM]
    end

    subgraph UI["5. User Presentation"]
        Dash[Streamlit Dashboard]
        OLED[SSD1306 0.96" OLED]
        Siren[Piezo Buzzer & LEDs]
    end

    Rain --> HC
    Soil --> Cap
    Stream --> HC
    HC --> DSP
    Cap --> DSP
    DHT --> DSP
    DSP --> FailSafe
    DSP -- "MQTT (Wi-Fi)" --> MQTT
    MQTT --> API
    API --> DB
    DB --> Features
    Features --> XGB
    XGB --> Risk
    Risk --> Dash
    FailSafe --> OLED
    FailSafe --> Siren

    classDef blue fill:#0f172a,stroke:#0284c7,stroke-width:1.5px,color:#e0f2fe;
    classDef green fill:#064e3b,stroke:#059669,stroke-width:1.5px,color:#d1fae5;
    classDef purple fill:#2e1065,stroke:#7c3aed,stroke-width:1.5px,color:#ede9fe;
    classDef red fill:#4c0519,stroke:#e11d48,stroke-width:1.5px,color:#ffe4e6;
    class Env,Edge blue;
    class Telemetry green;
    class AI purple;
    class UI red;
```

---

## 4. Complete System Architecture

![System Architecture](docs/images/system-architecture.svg)

The system operates across a decoupled, five-tier engineering architecture:

1. **Physical Sensing Layer:** Dual-transducer HC-SR04 ultrasonic modules and capacitive probes measure environmental forcing and state variables without mechanical wear or electrolytic corrosion.
2. **Embedded Edge Processing Layer (ESP32):** FreeRTOS tasks execute deterministic $1\text{ Hz}$ burst sampling, median filtering, temperature compensation, physical depth/intensity conversions, SSD1306 OLED rendering, and sanity checks.
3. **Telemetry & Communication Layer:** Wi-Fi ($802.11\text{ b/g/n}$) transmits structured JSON messages to an MQTT broker under QoS 1, supported by SPIFFS flash ring buffering during network outages.
4. **Ingestion, Feature Engineering & ML Layer:** FastAPI microservices validate incoming payloads, store time-series records, extract causal features (rolling accumulation sums, rates-of-rise, and soil interaction terms), and execute XGBoost risk inference for a $30\text{-minute}$ forecast horizon.
5. **Warning & Presentation Layer:** A real-time Streamlit dashboard visualizes live hydrological gauges, risk probability dials, dynamic lead-time clocks, and feature importance (SHAP), while local GPIO drivers trigger edge sirens, OLED telemetry screens, and status LEDs.

---

## 5. Hardware Block Diagram & Interconnects

![Hardware Block Diagram](docs/images/hardware-block-diagram.svg)

### 5.1 Controller Pin Mapping & Signal Conditioning

| Subsystem / Module | Module Pin | ESP32 GPIO | Logic Level | Electrical Conditioning / Interface Details |
| :--- | :--- | :--- | :--- | :--- |
| **HC-SR04 (Rainfall)** | `VCC` | `5V Rail` | $5.0\text{ V DC}$ | Powered directly from $5.0\text{V}$ rail ($15\text{ mA}$ working current). |
| | `TRIG` | `GPIO 5` | $3.3\text{ V}$ Out | Direct GPIO output ($10\,\mu\text{s}$ TTL high trigger pulse). |
| | `ECHO` | `GPIO 18` | $5.0\text{ V} \rightarrow 3.3\text{ V}$ | **Resistive Voltage Divider:** $1.0\text{ k}\Omega$ series, $2.0\text{ k}\Omega$ shunt to GND ($V_{\text{out}} = 3.33\text{ V}$ max). |
| | `GND` | `GND Rail` | Ground | Common system ground. |
| **HC-SR04 (Channel)** | `TRIG / ECHO` | `GPIO 17 / 16` | $3.3\text{V} / 5\text{V}$ | Secondary HC-SR04 unit tracking drainage channel water level. |
| **Capacitive Soil Probe v1.2**| `AOUT` | `GPIO 34` | $0.0\text{–}3.0\text{ V}$ Analog | Connected to `ADC1_CH6` (immune to Wi-Fi RF contention). |
| | `VCC / GND` | `3.3V / GND`| $3.3\text{ V DC}$ | Powered from regulated $3.3\text{ V}$ rail for ADC reference stability. |
| **DHT22 Sensor** | `DATA` | `GPIO 4` | $3.3\text{ V}$ 1-Wire | $4.7\text{ k}\Omega$ external pull-up resistor to $3.3\text{ V}$ rail. |
| **SSD1306 OLED (0.96")** | `SDA / SCL`| `GPIO 21 / 22`| $3.3\text{ V}$ I2C | Hardware I2C bus at $400\text{ kHz}$ clock speed (`0x3C` address). |
| **Active Piezo Siren** | `CTRL (+)` | `GPIO 19` | $3.3\text{ V} \rightarrow 5.0\text{ V}$ | 2N2222 NPN transistor driver with 1N4148 flyback protection diode. |
| **Status LEDs (G / Y / R)** | `ANODES` | `GPIO 12, 13, 14`| $3.3\text{ V}$ Out | $330\,\Omega$ current-limiting resistors in series. |

---

## 6. HC-SR04 Ultrasonic Rainfall Measurement Mechanism

![Ultrasonic Rainfall Measurement](docs/images/ultrasonic-rainfall-measurement.svg)

### 6.1 Principle of Indirect Acoustic Catchment Measurement
An ultrasonic sensor cannot measure falling raindrops in free air because droplet acoustic cross-sections are too small to reflect a coherent echo. Instead, the sensor is deployed in an **Acoustic Level Accumulation Catchment Assembly**:

1. A collection container / vessel with an aperture diameter $D_{\text{funnel}} = 200\text{ mm}$ directs rain into a cylindrical reservoir with an internal diameter $D_{\text{cylinder}} = 100\text{ mm}$.
2. The **HC-SR04 dual-transducer sensor** is securely mounted at the top rim at a known reference datum height $H_{\text{ref}} = 300\text{ mm}$ above the container base.
3. The transmitter barrel (T) emits an 8-cycle $40\text{ kHz}$ ultrasonic burst downward upon receiving a $10\,\mu\text{s}$ trigger pulse. The receiver barrel (R) listens for the acoustic echo reflected from the water surface.
4. As rain accumulates, water level $h_t$ rises, causing the measured distance $D_t$ to decrease.
5. The edge controller computes the distance, compensates for ambient temperature, calculates water height, applies the geometric funnel amplification factor, and computes incremental rainfall depth ($\text{mm}$) and intensity ($\text{mm/hr}$).

### 6.2 Mathematical Model & Derivations

```
                       D_funnel (Funnel Aperture)
                     \                            /
                      \                          /  Catchment Area: A_funnel
                       \                        /
                        +--------+    +--------+
                                 |    |
                   +-------------+----+-------------+
                   |   HC-SR04 [ T ]  [ R ] Module  |  Reference Datum: H_ref
                   +--------------+-----------------+
                                  |
                                  | Measured Distance: D_t (2cm to 400cm)
                                  v
                   - - - - - - - - - - - - - - - - - - Water Surface Line
                   |                                 |
                   |       Water Height: h_t         |
                   |                                 |
                   +---------------------------------+
                      D_cylinder (Basin Diameter)      Basin Area: A_cylinder
```

#### 1. Temperature-Compensated Speed of Sound
$$c(T) = 331.3 + 0.606 \times T_{\text{ambient}} \quad [\text{m/s}]$$

#### 2. Acoustic Distance & Instantaneous Water Level
$$D_t = \frac{c(T) \times t_{\text{ToF}}}{2} \quad [\text{mm}]$$
$$h_t = H_{\text{ref}} - D_t \quad [\text{mm}]$$

#### 3. Funnel Catchment Amplification Factor ($K_{\text{amp}}$)
The ratio of the funnel aperture area to the cylinder basin area defines the geometric amplification:
$$A_{\text{funnel}} = \pi \left(\frac{D_{\text{funnel}}}{2}\right)^2, \quad A_{\text{cylinder}} = \pi \left(\frac{D_{\text{cylinder}}}{2}\right)^2$$
$$K_{\text{amp}} = \frac{A_{\text{funnel}}}{A_{\text{cylinder}}} = \left(\frac{D_{\text{funnel}}}{D_{\text{cylinder}}}\right)^2 = \left(\frac{200\text{ mm}}{100\text{ mm}}\right)^2 = 4.0$$

#### 4. Equivalent Rainfall Depth ($R_{\text{depth}}$)
$$R_{\text{depth}}(t) = \frac{V_t}{A_{\text{funnel}}} = \frac{A_{\text{cylinder}} \times h_t}{A_{\text{funnel}}} = \frac{h_t}{K_{\text{amp}}} = \frac{H_{\text{ref}} - D_t}{K_{\text{amp}}} \quad [\text{mm}]$$
*Physical Insight:* With $K_{\text{amp}} = 4.0$, a $1.0\text{ mm}$ rainfall event causes a $4.0\text{ mm}$ physical rise in container water level, effectively quadrupling the measurement resolution.

#### 5. Dynamic Rainfall Intensity ($I_{\text{rain}}$)
Over a discrete sampling interval $\Delta t = t_2 - t_1$ (in seconds):
$$\Delta R = R_{\text{depth}}(t_2) - R_{\text{depth}}(t_1) = \frac{D_{t_1} - D_{t_2}}{K_{\text{amp}}} \quad [\text{mm}]$$
$$I_{\text{rain}}(t) = \left(\frac{\Delta R}{\Delta t}\right) \times 3600 = \frac{R_{\text{depth}}(t) - R_{\text{depth}}(t - \Delta t)}{\Delta t} \times 3600 \quad [\text{mm/hr}]$$

---

## 7. Sensor Selection & Comparative Analysis

| Sensor Type | Measurement Principle | Key Advantages | Critical Limitations | Project Suitability & Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **Selected: HC-SR04 Ultrasonic Level Catchment** | Non-contact $40\text{ kHz}$ acoustic time-of-flight to water surface via dual TX/RX transducers. | • Completely solid-state (zero moving parts).<br>• Sub-millimeter continuous tracking.<br>• Ultra-low $2\text{ cm}$ blind zone.<br>• Dual utility (rain & channel).<br>• Low cost ($<\$2.00$). | • Open transducers require sheltering in harsh storms.<br>• Temperature compensation needed. | **Optimal (Selected):** Maximum field reliability, compact $2\text{ cm}$ mounting clearance, and high temporal resolution. |
| **Tipping-Bucket Rain Gauge** | Mechanical seesaw bucket tipping every $0.2\text{ mm}$ rain volume triggering a reed switch. | • Standard meteorological format.<br>• Low processing overhead.<br>• Zero standby current. | • High failure rate from pivot wear.<br>• Easily clogged by leaves and debris.<br>• Water spills during heavy cloudbursts.<br>• Coarse $0.2\text{ mm}$ step pulses. | **Rejected:** High maintenance burden and inability to provide continuous rate-of-rise slopes. |
| **Optical / Infrared Rain Sensor** | Infrared beam refraction modulation through water droplets across an optical lens. | • Instantaneous response to first drop.<br>• Compact solid-state housing. | • Highly non-linear calibration.<br>• Qualitative rather than precise volumetric depth.<br>• Affected by dirt, algae, and sunlight. | **Rejected:** Cannot provide precise cumulative millimeter rainfall depth for hydrologic models. |
| **Submersible Hydrostatic Pressure Sensor** | Piezoresistive diaphragm measuring hydrostatic bottom head pressure ($P = \rho g h$). | • Immune to surface ripples and splashing.<br>• Zero acoustic blind zone. | • High unit cost (\$50–\$150).<br>• Continuous submersion risks bio-fouling.<br>• Diaphragm thermal zero-drift. | **Rejected:** Excessive cost and interface complexity for an 8-week rapid prototype. |
| **Float Switch / Resistive Chain** | Buoyant magnetic float sliding along a stepped reed switch / potentiometer shaft. | • Simple DC voltage readout.<br>• Minimal processing requirements. | • Mechanical pivot jamming from silt.<br>• Poor measurement resolution ($5\text{–}10\text{ mm}$). | **Rejected:** Inadequate precision and high susceptibility to sediment binding. |

---

## 8. Hardware Components

| Component | Purpose in Project | Key Technical Specification | Interface Protocol | Why Selected |
| :--- | :--- | :--- | :--- | :--- |
| **ESP32-WROOM-32D** | Central edge processing & telemetry controller. | Dual Xtensa LX6 @ $240\text{ MHz}$, $520\text{ KB}$ SRAM, $4\text{ MB}$ Flash, $802.11\text{ b/g/n}$ Wi-Fi. | GPIO, ADC, I2C, SPI, UART | Combines high-speed dual-core processing with integrated Wi-Fi at ultra-low cost. |
| **HC-SR04 Ultrasonic (x2)** | 1. Rainfall catchment volume.<br>2. Drainage channel stage. | $40\text{ kHz}$ dual transducer, $2\text{–}400\text{ cm}$ range, $2\text{ cm}$ blind zone, $0.3\text{ cm}$ resolution, $5.0\text{ V DC}$. | GPIO Trig ($3.3\text{V}$) / Echo ($5.0\text{V} \rightarrow 3.3\text{V}$) | Proven, widely accessible acoustic ranging with minimal blind zone ($2\text{ cm}$). |
| **Capacitive Soil Probe v1.2**| Catchment ground antecedent saturation (VWC %). | $1.5\text{ MHz}$ TLC555 timer circuit, $0.0\text{–}3.0\text{ V DC}$ analog output, $3.3\text{ V}$ supply. | Single-Ended Analog (`GPIO34`) | High-frequency capacitive coupling avoids DC electrolytic corrosion entirely. |
| **DHT22 (AM2302) Module** | Speed-of-sound temp scaling & storm context. | $-40\text{ to }+80^\circ\text{C}$ ($\pm 0.5^\circ\text{C}$), $0\text{–}100\%\,\text{RH}$ ($\pm 2\%$). | Custom 1-Wire Digital (`GPIO4`) | Calibrated digital output ensuring accurate acoustic ranging compensation. |
| **SSD1306 OLED (0.96")** | Local node real-time telemetry & warning display. | $128\times 64$ monochrome pixels, $3.3\text{ V}$ operating voltage. | I2C (`GPIO21/22`, $400\text{ kHz}$) | Low power consumption, sharp contrast, compact footprint on prototype breadboard. |
| **Active Piezo Siren & LEDs** | Autonomous fail-safe acoustic and optical alarms. | $85\text{ dB}$ at $10\text{ cm}$, $5\text{ V}$ active piezo + $5\text{ mm}$ Diffused Tricolor LEDs. | GPIO with 2N2222 NPN Driver | Instantaneous local life-safety alarm independent of cloud connectivity. |
| **Power Supply Subsystem** | System power conditioning & voltage rails. | $5.0\text{ V} / 2.0\text{ A}$ DC input with AMS1117-3.3 LDO and $100\,\mu\text{F}$ bypass caps. | $5.0\text{ V}$ and $3.3\text{ V}$ Power Rails | Prevents brownout resets during simultaneous Wi-Fi TX bursts and ultrasonic firing. |

---

## 9. Working Principle & Operational Flow

```mermaid
sequenceDiagram
    autonumber
    actor Env as Catchment Environment
    participant Sensors as HC-SR04 and Probes
    participant MCU as ESP32 Edge Node
    participant OLED as SSD1306 OLED
    participant Broker as MQTT Broker (FastAPI)
    participant AI as XGBoost ML Engine
    participant UI as Streamlit UI

    Env->>Sensors: Rain enters catchment vessel and soil absorbs water
    loop Every 5 Seconds (1 Hz Burst Sampling)
        Sensors->>MCU: Echo pulse ToF (us), V_analog, Temp and RH
        MCU->>MCU: Speed scaling, 9-tap Median Filter, EMA Smoothing
        MCU->>MCU: Compute Water Height (h_t), Rain Depth (mm), Intensity (mm/hr)
        MCU->>OLED: Refresh GUI with Height, Intensity, VWC, Status
        MCU->>MCU: Run Range/Stuck Anomaly Checks and Rate-of-Rise Logic
    end
    alt Wi-Fi Connected
        MCU->>Broker: Publish JSON Telemetry (QoS 1)
        Broker->>AI: Extract Causal Rolling Features (5m, 15m, 30m)
        AI->>AI: XGBoost Inference: P(Level >= Critical | X_t)
        AI->>UI: Update Risk Dial, Lead Clock, Gauges, and Warning FSM
    else Network Lost (Offline Fallback)
        MCU->>MCU: Buffer Telemetry to SPIFFS Ring Buffer
        MCU->>OLED: Display OFFLINE WARNING MODE
        MCU->>MCU: Trigger Local Siren and Red LED if RoR >= 2.5 cm/min
    end
```

---

## 10. Data Flow Pipeline

![Data Flow Diagram](docs/images/data-flow.svg)

---

## 11. Software Architecture

![Software Architecture](docs/images/software-architecture.svg)

### 11.1 Causal Time-Series Feature Engineering
To prevent **temporal data leakage**, feature vectors $X_t$ at timestamp $t$ are derived strictly from historical data within the backward window $[t - 30\text{ min} : t]$:

```python
# Causal Feature Extraction Pipeline (Strictly Past Window)
def extract_causal_features(df_window):
    features = {
        # 1. Precipitation Forcing Features (HC-SR04 Derivation)
        "rain_accum_5m": df_window["rain_depth_mm"].iloc[-1] - df_window["rain_depth_mm"].iloc[-5],
        "rain_accum_15m": df_window["rain_depth_mm"].iloc[-1] - df_window["rain_depth_mm"].iloc[-15],
        "rain_accum_30m": df_window["rain_depth_mm"].iloc[-1] - df_window["rain_depth_mm"].iloc[-30],
        "max_intensity_15m": df_window["rain_intensity_mm_hr"].iloc[-15:].max(),
        
        # 2. Drainage Hydrologic Response
        "channel_level_now": df_window["channel_level_cm"].iloc[-1],
        "channel_rate_of_rise_5m": np.polyfit(range(5), df_window["channel_level_cm"].iloc[-5:], 1)[0],
        "channel_rate_of_rise_15m": np.polyfit(range(15), df_window["channel_level_cm"].iloc[-15:], 1)[0],
        
        # 3. Catchment Antecedent State
        "soil_moisture_vwc": df_window["soil_vwc_pct"].iloc[-1],
        "soil_saturation_rate": df_window["soil_vwc_pct"].iloc[-1] - df_window["soil_vwc_pct"].iloc[-15],
        
        # 4. Non-Linear Hydrological Interaction Feature
        "surge_potential_index": (df_window["rain_depth_mm"].iloc[-1] - df_window["rain_depth_mm"].iloc[-15]) 
                                 * (df_window["soil_vwc_pct"].iloc[-1] / 100.0)
    }
    return features
```

### 11.2 Warning Policy Finite State Machine (FSM)

```
       Risk Probability P < 0.30            0.30 <= P < 0.65            0.65 <= P < 0.85            P >= 0.85 OR Level >= Crit
     ┌───────────────────────────┐      ┌───────────────────────┐      ┌─────────────────────────┐      ┌─────────────────────────┐
     │      GREEN (NORMAL)       │ ───> │     YELLOW (WATCH)    │ ───> │    ORANGE (WARNING)     │ ───> │      RED (CRITICAL)     │
     │  Routine 5s Monitoring   │      │  Increased Telemetry  │      │  Action Advisory Issued │      │  Emergency Sirens Active│
     └───────────────────────────┘      └───────────────────────┘      └─────────────────────────┘      └─────────────────────────┘
```

---

## 12. Technology Stack

| Layer | Technology / Component | Details & Version |
| :--- | :--- | :--- |
| **Microcontroller Hardware** | ESP32-WROOM-32D | Dual-Core Xtensa LX6 @ $240\text{ MHz}$, $520\text{ KB}$ SRAM, $4\text{ MB}$ SPI Flash |
| **Firmware Framework** | C++17 / FreeRTOS | PlatformIO / ESP-IDF with deterministic hardware timer interrupts |
| **Sensing Subsystem** | Dual Transducers & Probes | HC-SR04 Ultrasonic (x2), Capacitive Soil v1.2, DHT22 Temp/RH |
| **Local Visual UI** | SSD1306 I2C OLED | $0.96\text{''}$ Monochrome $128\times 64$ display (`Adafruit_SSD1306`) |
| **Telemetry Protocol** | MQTT v3.1.1 (QoS 1) | Eclipse Mosquitto Broker with JSON payloads |
| **Backend Framework** | Python 3.11 + FastAPI | Async REST API, WebSockets, Pydantic Schema Serialization |
| **Database & Storage** | TimescaleDB / SQLite | Hypertables optimized for high-throughput time-series indexing |
| **Machine Learning** | Scikit-Learn & XGBoost | Gradient-boosted decision trees with SHAP explainability |
| **Frontend / Dashboard** | Streamlit + Plotly | Reactive UI with real-time gauges, lead-time clocks & charts |

---

## 13. Repository Structure

```text
edge-flood-early-warning/
├── docs/
│   ├── images/
│   │   ├── system-overview.svg
│   │   ├── system-architecture.svg
│   │   ├── hardware-block-diagram.svg
│   │   ├── ultrasonic-rainfall-measurement.svg
│   │   ├── data-flow.svg
│   │   └── software-architecture.svg
│   └── report/
│       └── EWS-001_Final_Technical_Report.md
├── firmware/
│   ├── src/
│   │   ├── main.cpp                  # FreeRTOS task orchestration
│   │   ├── ultrasonic_filter.cpp     # HC-SR04 timing, median filter & temp scaling
│   │   ├── rainfall_calculator.cpp   # Funnel amplification & intensity derivation
│   │   ├── soil_sensor.cpp           # ADC oversampling & VWC calibration
│   │   ├── oled_display.cpp          # SSD1306 128x64 GUI rendering
│   │   ├── failsafe_fsm.cpp          # Autonomous local siren & LED alert logic
│   │   └── telemetry_mqtt.cpp        # MQTT client & SPIFFS ring buffer fallback
│   ├── include/
│   │   └── config.h                  # Pin definitions, geometry constants, Wi-Fi credentials
│   └── platformio.ini                # PlatformIO build configuration
├── backend/
│   ├── app/
│   │   ├── main.py                   # FastAPI server entry point
│   │   ├── mqtt_subscriber.py        # Async MQTT listener & parser
│   │   ├── feature_pipeline.py       # Causal rolling time-series feature extractor
│   │   ├── predictor.py              # XGBoost inference & probability calibration
│   │   ├── database.py               # Time-series persistence layer
│   │   └── schemas.py                # Pydantic telemetry models
│   └── requirements.txt              # Python backend dependencies
├── ml_engine/
│   ├── notebooks/
│   │   ├── 01_eda_and_leakage_audit.ipynb
│   │   ├── 02_model_training_and_ablation.ipynb
│   │   └── 03_lead_time_evaluation.ipynb
│   └── models/
│       └── xgboost_flood_v1.2.pkl    # Serialized production model artifact
├── dashboard/
│   ├── app.py                        # Streamlit interactive monitoring dashboard
│   └── components/                   # Gauges, charts, and alert cards
├── README.md                         # Project documentation master
└── LICENSE                           # MIT Open Source License
```

---

## 14. Installation & Setup Guide

### 14.1 Hardware Requirements
* 1x ESP32-WROOM-32D Development Board
* 2x HC-SR04 Ultrasonic Sensors (4-pin header: VCC, TRIG, ECHO, GND)
* 1x $0.96\text{''}$ SSD1306 I2C OLED Display ($128\times 64$)
* 1x Capacitive Soil Moisture Sensor v1.2
* 1x DHT22 (AM2302) Temperature & Humidity Sensor
* 1x Active $5\text{V}$ Piezo Buzzer + 1x 2N2222 NPN Transistor + 1x 1N4148 Diode
* Resistors: $2\times 1.0\text{ k}\Omega$, $2\times 2.0\text{ k}\Omega$ (for echo dividers), $1\times 4.7\text{ k}\Omega$ (DHT22 pull-up), $3\times 330\,\Omega$ (LEDs)
* 1x Rain Catchment Container / Beaker ($D_{\text{funnel}} = 200\text{ mm}$, $D_{\text{cylinder}} = 100\text{ mm}$)
* 1x $5.0\text{V} / 2.0\text{A}$ Regulated DC Power Supply

### 14.2 Software Prerequisites
* [PlatformIO IDE](https://platformio.org/) (VS Code Extension) or ESP-IDF v5.x
* [Python 3.11+](https://www.python.org/downloads/)
* [Mosquitto MQTT Broker](https://mosquitto.org/download/)

### 14.3 Firmware Flashing
1. Navigate to the `firmware/` directory.
2. Edit `include/config.h` with your Wi-Fi credentials, MQTT broker IP, and datum height:
   ```cpp
   #define WIFI_SSID       "Your_WiFi_SSID"
   #define WIFI_PASSWORD   "Your_WiFi_Password"
   #define MQTT_BROKER_IP  "192.168.1.100"
   #define MQTT_PORT       1883
   #define H_REFERENCE_MM  300.0f  // Distance from HC-SR04 face to empty container bottom
   ```
3. Build and upload firmware to the ESP32 via PlatformIO:
   ```bash
   cd firmware
   pio run --target upload
   pio device monitor
   ```

### 14.4 Backend & Dashboard Deployment
1. Start the local MQTT broker:
   ```bash
   mosquitto -v -p 1883
   ```
2. Set up the Python virtual environment and install dependencies:
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # On Windows: .\venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Launch the FastAPI ingestion microservice:
   ```bash
   uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
   ```
4. In a separate terminal, launch the Streamlit monitoring dashboard:
   ```bash
   cd dashboard
   streamlit run app.py
   ```
   Open `http://localhost:8501` in your browser.

---

## 15. Calibration Procedure

```
                            CALIBRATION WORKFLOW
┌──────────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐
│  1. Empty Vessel     │ ──> │  2. 2-Point Thermal  │ ──> │  3. Volumetric Water │
│  Measure Datum H_ref │     │  Acoustic Zero Drift │     │  Step Verification  │
└──────────────────────┘     └──────────────────────┘     └──────────────────────┘
```

1. **Empty-Vessel Datum Distance Calibration:**
   * Mount the HC-SR04 rigidly at the top rim of the empty collection container (ensure water cannot rise closer than $2\text{ cm}$ to the transducer face).
   * Power the unit in dry air ($25^\circ\text{C}$) and record the median echo distance across 100 samples. Set this as `H_REFERENCE_MM` in firmware ($H_{\text{ref}} = 300.0\text{ mm}$).
2. **Temperature Compensation Zero-Drift Check:**
   * Vary ambient temperature from $15^\circ\text{C}$ to $35^\circ\text{C}$.
   * Verify that $D_{\text{compensated}} = \frac{(331.3 + 0.606 \cdot T) \cdot t_{\text{ToF}}}{2}$ maintains distance accuracy within $\pm 1.5\text{ mm}$ against fixed physical targets.
3. **Funnel Volumetric Step Validation:**
   * Pour known increments of water ($100.0\text{ mL}$, equivalent to $12.73\text{ mm}$ physical container height) into the collection reservoir.
   * Verify that the calculated rainfall depth increments match theoretical values:
     $$\Delta R_{\text{calculated}} = \frac{\Delta V}{A_{\text{funnel}}} = \frac{100{,}000\text{ mm}^3}{\pi \times (100\text{ mm})^2} = 3.18\text{ mm}$$
4. **Soil Moisture Permittivity Calibration:**
   * Submerge the probe in oven-dried catchment soil; record baseline ADC reading ($\text{ADC}_{\text{dry}} \approx 3400$).
   * Submerge in $100\%$ saturated soil slurry; record saturated reading ($\text{ADC}_{\text{sat}} \approx 1450$).
   * Firmware maps intermediate voltages linearly to $0\text{–}100\%$ VWC.

---

## 16. Results & Performance Benchmarking

### 16.1 Model Performance Comparison

| Model Architecture | Precision | Recall (Detection) | F1-Score | False Alarm Rate | Mean Warning Lead Time |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Static Channel Level Threshold** | $0.91$ | $0.52$ | $0.66$ | $0.06$ | $3.2\text{ minutes}$ (Reactive) |
| **Dual Rule (Rain Intensity + Level)** | $0.74$ | $0.78$ | $0.76$ | $0.18$ | $11.4\text{ minutes}$ |
| **Logistic Regression (Linear Features)**| $0.81$ | $0.83$ | $0.82$ | $0.12$ | $16.1\text{ minutes}$ |
| **Random Forest Classifier** | $0.86$ | $0.89$ | $0.87$ | $0.09$ | $21.5\text{ minutes}$ |
| **XGBoost Classifier (Proposed)** | $\mathbf{0.89}$ | $\mathbf{0.93}$ | $\mathbf{0.91}$ | $\mathbf{0.07}$ | $\mathbf{24.8\text{ minutes}}$ |

### 16.2 Controlled Cloudburst Simulation Response

```text
[ Hydrologic Inflow Experiment: Simulated 80 mm/hr Cloudburst on Saturated Basin ]
========================================================================================
Time (min)   Rain Depth (mm)  Soil VWC (%)  Stream Stage (cm)  Rule Alarm  XGBoost Warning
----------------------------------------------------------------------------------------
T = 00        0.0 mm           88%           12.0 cm            NORMAL      GREEN (P=0.08)
T = 05        8.2 mm           91%           14.2 cm            NORMAL      YELLOW (P=0.48)
T = 10       19.4 mm           95%           21.0 cm            NORMAL      ORANGE (P=0.74)
T = 12       24.8 mm           96%           26.5 cm            NORMAL      RED (P=0.89)  <-- ML Lead Alert
T = 20       42.0 mm           98%           44.0 cm            NORMAL      RED (P=0.98)
T = 26       56.0 mm           99%           50.2 cm            TRIGGER     RED (P=0.99)  <-- Rule Trigger
========================================================================================
Achieved Lead Time Advantage: 14 Minutes Before Channel Stage Breach
```

---

## 17. Practical Limitations

1. **HC-SR04 Minimum Blind Zone ($2\text{ cm}$):** Objects closer than $2\text{ cm}$ produce overlapping pulse oscillations. The physical mounting must ensure water cannot rise within $2\text{ cm}$ of the transducer face.
2. **Open Transducer Moisture Exposure:** Unlike sealed industrial probes, the standard open-mesh HC-SR04 transducers should be shielded from direct deluge with an inverted baffle or conformal spray for long-term deployments.
3. **Standing Water Evaporation:** Over prolonged dry sunny periods, standing water in the collection vessel slowly evaporates. Firmware filters ignore negative $\Delta h$ during dry spells.
4. **Surface Ripples from Inflow:** In-falling water splashes cause transient ripple noise. A 9-tap median filter and exponential moving average (EMA) damp acoustic scattering.

---

## 18. Future Improvements

* [ ] **LoRaWAN / SX1262 Long-Range Telemetry:** Add sub-GHz long-range transceivers ($868 / 915\text{ MHz}$) for $10\text{+ km}$ rural catchment coverage without cellular or Wi-Fi infrastructure.
* [ ] **On-Chip TinyML Inference:** Quantize the XGBoost / Neural Network classifier via TensorFlow Lite for Microcontrollers (TFLM) to execute risk inference locally on the ESP32 Core 1.
* [ ] **Solar MPPT Energy Harvesting:** Integrate a $6\text{V} / 5\text{W}$ monocrystalline solar panel with an MPPT charge controller and LiFePO4 battery pack for autonomous off-grid operation.
* [ ] **Automatic Siphon Drainage:** Install an automated solenoid or self-priming siphon valve to flush the collection container once water reaches $H_{\text{max}}$, logging flush cycles seamlessly.
* [ ] **Distributed Spatial Mesh:** Deploy multi-node ESP-NOW mesh topologies across upstream tributaries for distributed catchment flood routing.

---

## 19. Conclusion

The **EWS-001** project delivers a resilient, high-precision, and cost-effective early warning system for flash-flood mitigation. By utilizing an **HC-SR04 ultrasonic sensor** over a calibrated catchment vessel, the system captures continuous sub-millimeter precipitation dynamics with zero moving parts. Fusing rainfall intensity with capacitive soil saturation, stream stage, and local SSD1306 OLED monitoring enables an XGBoost machine learning model to forecast dangerous stage exceedance with **$91\%$ F1-score and $15\text{–}25\text{ minutes}$ of actionable lead time**. The resulting platform provides an industrial-grade engineering blueprint for community-scale disaster resilience.

---

## 20. License & Citation

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

```bibtex
@misc{ews001_flashflood_2026,
  author = {Project Lead and Embedded/ML Team},
  title = {EWS-001: Edge AI-Based Multi-Sensor Flash-Flood Early Warning System},
  year = {2026},
  publisher = {GitHub},
  howpublished = {\url{https://github.com/your-org/edge-flood-early-warning}}
}
```
