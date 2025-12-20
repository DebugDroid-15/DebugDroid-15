 AMAR KHERA | DEFENCE SYSTEMS ENGINEER :root{ --bg:#05060a; --panel:#0b0e18; --violet:#7a6cff; --blue:#4aa3ff; --cyan:#2dd4ff; --amber:#ffb454; --red:#ff5f5f; --text:#d7dcff; } \*{box-sizing:border-box} body{ margin:0; padding:26px; background:radial-gradient(circle at center, #0b0e1c 0%, var(--bg) 72%); color:var(--text); font-family:"JetBrains Mono","Courier New",monospace; text-shadow:0 0 2px rgba(122,108,255,.35); } /\* CRT Scanlines \*/ body::after{ content:""; position:fixed; inset:0; pointer-events:none; background:repeating-linear-gradient( to bottom, rgba(0,0,0,.32), rgba(0,0,0,.32) 1px, rgba(255,255,255,.02) 2px ); mix-blend-mode:overlay; } /\* Background Tech \*/ .micro-grid{ position:fixed; inset:0; pointer-events:none; background: repeating-linear-gradient(to right, rgba(74,163,255,.12) 0, rgba(74,163,255,.12) 1px, transparent 1px, transparent 56px), repeating-linear-gradient(to bottom, rgba(74,163,255,.12) 0, rgba(74,163,255,.12) 1px, transparent 1px, transparent 56px); opacity:.18; } .glyphs{ position:fixed; inset:0; pointer-events:none; background: linear-gradient(transparent 85%, rgba(122,108,255,.35)), repeating-linear-gradient(to right, rgba(122,108,255,.08) 0, rgba(122,108,255,.08) 1px, transparent 1px, transparent 34px); animation:glyphFall 7s linear infinite; } @keyframes glyphFall{to{background-position:0 300px}} .alert{ color:var(--red); font-weight:bold; animation:alertBlink 1.2s steps(1) infinite; } @keyframes alertBlink{50%{opacity:.4}} h1,h2,h3{ color:#eef1ff; text-shadow:0 0 10px rgba(122,108,255,.6); } hr{ border:none; height:1px; margin:30px 0; background:linear-gradient(to right, transparent, var(--violet), transparent); } .grid{ display:grid; grid-template-columns:repeat(3,1fr); gap:18px; } .panel{ background:rgba(11,14,24,.88); padding:18px; border-left:4px solid var(--violet); box-shadow:0 0 22px rgba(74,163,255,.18); } pre{ margin:0; white-space:pre-wrap; font-size:14px; } .cursor::after{ content:"█"; margin-left:6px; animation:blink 1s steps(1) infinite; } @keyframes blink{50%{opacity:0}} @media(max-width:1000px){ .grid{grid-template-columns:1fr} }

⟨⟨ AMAR KHERA ⟩⟩
================

![](https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&size=28&pause=700&color=7A6CFF&center=true&vCenter=true&width=1000&lines=DEFENCE+ELECTRONICS+%26+MICROELECTRONICS;Drone+Avionics+%7C+ISR+%7C+Embedded+AI;RTOS+Driven+Systems+for+Hostile+Environments)

* * *

### ⚙️ MICROELECTRONICS & HARDWARE

• MCU / SoC design (ESP32, ARM Cortex)
• Mixed-signal interfacing
• EMI/EMC-conscious PCB routing
• Multi-layer power & signal isolation
• Brownout, watchdog & reset logic

* * *

### 🔋 POWER & RELIABILITY

• Li-ion / LiPo power modeling
• Peak-current & surge handling
• Thermal derating
• Safe-state recovery logic
• Long-duration endurance planning

### 🛩️ DRONE & AVIONICS SYSTEMS

• Flight-control abstraction layers
• IMU + GPS + Barometer fusion
• Autonomous waypoint navigation
• Manual override & RTH failsafes
• Payload-aware control loops

* * *

### 🧠 RTOS TIMING & SCHEDULING

RTOS Model : Preemptive (FreeRTOS-style)

Time ─────────────────────────────────────────▶

\[ Sensor Read \] ████
\[ IMU Fusion  \]     ██████
\[ Control PID \]           ████
\[ Motor PWM  \]                ██
\[ AI Infer   \]     ██████████
\[ Telemetry  \]                     ███

• Hard real-time control tasks isolated
• AI tasks run at lower priority
• Watchdog monitors deadline misses
• Deterministic motor update loop

### 📡 ISR / RF / EW AWARENESS

• RF spectrum monitoring
• Interference detection
• Adaptive comms behavior
• Low-signature modes

STATUS : EW ACTIVITY DETECTED

* * *

### 🎯 MISSION PROFILES

SURVEILLANCE MODE
• Persistent loitering
• Sensor-heavy, low-speed
• Power-optimized AI inference

STRIKE / INTERCEPT MODE
• High-speed control loops
• Reduced comms chatter
• Aggressive PID tuning
• Thermal & power spikes allowed

LOGISTICS / SUPPORT MODE
• Payload-priority control
• Energy-aware routing
• Redundant navigation sensors

* * *

### 🧪 VALIDATION & TESTING

• RTOS task stress testing
• Timing jitter analysis
• Fault injection (sensor loss)
• EMI & power stress tests
• Field validation loops

* * *

☕ OPERATIONAL STATE
-------------------

Microelectronics Stack : STABLE
RTOS Scheduler         : NOMINAL
Flight Control         : LOCKED
AI Inference           : ACTIVE
Mission Profile        : ISR / AUTONOMOUS
