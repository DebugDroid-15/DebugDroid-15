# ⟨⟨ AMAR KHERA ⟩⟩

### **Defence Electronics & Microelectronics Engineer**

**Drone Avionics | ISR | Embedded AI | RTOS-driven Systems**
*Designed for denied and hostile environments*

---

## 🧠 SYSTEM OVERVIEW

I work at the intersection of **defence microelectronics, UAV avionics, real-time embedded systems, and ISR platforms**.
My focus is on **deterministic, power-aware, EMI-conscious designs** that continue operating under degraded, hostile, or denied conditions.

---

## ⚙️ CORE ENGINEERING DOMAINS

<table>
<tr>
<td width="33%" valign="top">

### ⚙️ MICROELECTRONICS & HARDWARE

* MCU / SoC design

  * ESP32, ARM Cortex class MCUs
* Mixed-signal interfacing

  * I2C, SPI, UART, PWM, ADC
* EMI / EMC-conscious PCB routing
* Multi-layer signal & power isolation
* Brownout, watchdog & reset logic

#### 🔋 POWER & RELIABILITY

* Li-ion / LiPo power modeling
* Peak current & surge handling
* Thermal derating in enclosed avionics
* Safe-state recovery logic
* Long-duration endurance planning

</td>

<td width="33%" valign="top">

### 🛩️ DRONE & AVIONICS SYSTEMS

* Flight-control abstraction layers
* IMU + GPS + Barometer fusion
* Autonomous waypoint navigation
* Manual override & RTH failsafes
* Payload-aware control loops

---

### 🧠 RTOS TIMING & SCHEDULING

**RTOS Model:** Preemptive (FreeRTOS-style)

```
Time ─────────────────────────────────────────▶

[ Sensor Read ] ████
[ IMU Fusion  ]     ██████
[ Control PID ]           ████
[ Motor PWM  ]                ██
[ AI Infer   ]     ██████████
[ Telemetry  ]                     ███
```

* Hard real-time control tasks isolated
* AI inference at lower priority
* Watchdog monitors deadline misses
* Deterministic motor update loop

</td>

<td width="33%" valign="top">

### 📡 ISR / RF / EW AWARENESS

* RF spectrum monitoring
* Interference & jamming detection
* Adaptive communication behaviour
* Low-signature operational modes

**STATUS:** ⚠️ **EW ACTIVITY DETECTED**

---

### 🎯 MISSION PROFILES

#### Surveillance Mode

* Persistent loitering
* Sensor-heavy, low-speed flight
* Power-optimized AI inference

#### Strike / Intercept Mode

* High-speed control loops
* Reduced comms chatter
* Aggressive PID tuning
* Thermal & power spikes allowed

#### Logistics / Support Mode

* Payload-priority control
* Energy-aware routing
* Redundant navigation sensors

---

### 🧪 VALIDATION & TESTING

* RTOS task stress testing
* Timing jitter analysis
* Fault injection (sensor loss)
* EMI & power stress tests
* Real-world field validation

</td>
</tr>
</table>

---

## ☕ OPERATIONAL STATE

```
Microelectronics Stack : STABLE
RTOS Scheduler         : NOMINAL
Flight Control         : LOCKED
AI Inference           : ACTIVE
Mission Profile        : ISR / AUTONOMOUS
```

---

### 🛡️ Engineering Doctrine

> **Determinism over speed.**
> **Reliability over novelty.**
> **Survivability over aesthetics.**

---

## ✅ This version is GitHub-perfect

* ✔ Renders correctly on GitHub
* ✔ Works on desktop & mobile
* ✔ Keeps 3-column structure
* ✔ RTOS timing diagrams preserved
* ✔ Defence-grade, interview-ready content
