<!-- ===================== HEADER ===================== -->

<div align="center">

👋 Hi, I'm Siddesh Nagasundaram

Electronics & Communication Engineering | Embedded Systems | FPGA | VLSI | Wireless Communication

<a href="mailto:siddeshsundar10@gmail.com">
<img src="https://img.shields.io/badge/Email-siddeshsundar10%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/siddesh-n-1022012b8">
<img src="https://img.shields.io/badge/LinkedIn-Siddesh%20Nagasundaram-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=180&section=header&text=Hardware%20%2B%20Software&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=35" width="100%" alt="Header banner"/>

</div>

🚀 About Me

I'm an Electronics and Communication Engineering undergraduate with a strong interest in building systems where hardware, software, communication, and intelligent algorithms meet.

My core interests include:

🔌 Embedded Systems & Microcontrollers

🧩 FPGA & Digital System Design

📡 Wireless Communication & 5G Networks

💻 VLSI & IC Design

📐 Antenna Design & RF

🧠 Machine Learning for intelligent systems

🔬 Signal Processing & DSP

I enjoy moving from simulation → hardware design → implementation → testing, with a growing focus on real-time and low-level hardware-software integration.

🛠️ Technical Stack

💻 Programming & HDL

<p>
<img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white"/>
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Embedded%20C-283593?style=for-the-badge&logo=c&logoColor=white"/>
<img src="https://img.shields.io/badge/Verilog-8B0000?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/8051%20Assembly-333333?style=for-the-badge"/>
</p>

⚙️ Embedded Platforms

<p>
<img src="https://img.shields.io/badge/Altera%20DE10%20FPGA-Cyclone%20V-6A1B9A?style=for-the-badge"/>
<img src="https://img.shields.io/badge/STM32-ARM%20Cortex--M-03234B?style=for-the-badge"/>
<img src="https://img.shields.io/badge/8051-Microcontroller-455A64?style=for-the-badge"/>
<img src="https://img.shields.io/badge/8086-Microprocessor-607D8B?style=for-the-badge"/>
</p>

🔬 EDA, Simulation & Engineering Tools

<p>
<img src="https://img.shields.io/badge/Cadence%20Virtuoso-VLSI-CC0000?style=for-the-badge"/>
<img src="https://img.shields.io/badge/LTspice-Circuit%20Simulation-1976D2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/MATLAB-Simulation-FF6F00?style=for-the-badge&logo=mathworks&logoColor=white"/>
<img src="https://img.shields.io/badge/Simulink-DSP-FF6F00?style=for-the-badge&logo=mathworks&logoColor=white"/>
<img src="https://img.shields.io/badge/ANSYS%20HFSS-Antenna%20Design-8E24AA?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Proteus-IDE-37474F?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Keil-µVision-00695C?style=for-the-badge"/>
</p>

📡 Networking & AI

<p>
<img src="https://img.shields.io/badge/NS--3-5G%20Simulation-1565C0?style=for-the-badge"/>
<img src="https://img.shields.io/badge/XGBoost-AI%20Prediction-EC6B23?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Cisco%20Packet%20Tracer-Networking-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white"/>
<img src="https://img.shields.io/badge/UART-Embedded%20Communication-546E7A?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPI-Embedded%20Communication-546E7A?style=for-the-badge"/>
<img src="https://img.shields.io/badge/I²C-Embedded%20Communication-546E7A?style=for-the-badge"/>
</p>

🌟 Featured Projects

📡 Adaptive QoS Routing in 5G Networks

An enhanced end-to-end NS-3 telemetry-to-ML framework for intelligent, proactive and energy-aware QoS routing across a 315-node heterogeneous 5G network.

 Key Enhancements:

 • AI-driven proactive congestion prediction using dual XGBoost models

 • Energy-aware routing with admission control and sleep/wake scheduling

 • Mobility prediction for proactive handovers

 • Multi-cell coordination for global congestion awareness

 • Built an end-to-end NS-3 telemetry → ML pipeline

 • Generated approximately 1.87 million telemetry samples

 • Validated the framework through approximately 100 simulations

 • Achieved 25% lower average latency compared with reactive routing

 • Achieved 40% lower packet loss compared with reactive routing

 System Architecture:

                 ┌───────────────────────────┐
                 │      315-Node 5G Network  │
                 │  UE • eNB • IoT • Core    │
                 └─────────────┬─────────────┘
                               │
                               ▼
                 ┌───────────────────────────┐
                 │     NS-3 Telemetry        │
                 │  Network & QoS Monitoring │
                 └─────────────┬─────────────┘
                               │
                               ▼
                 ┌───────────────────────────┐
                 │       ML Pipeline         │
                 │   Dual XGBoost Models     │
                 └─────────────┬─────────────┘
                               │
             ┌─────────────────┼─────────────────┐
             ▼                 ▼                 ▼
       Congestion          Mobility          Network-wide
       Prediction         Prediction        Awareness
             │                 │                 │
             └─────────────────┼─────────────────┘
                               ▼
                 ┌───────────────────────────┐
                 │    Intelligent Routing    │
                 │ QoS + Energy + Admission  │
                 └─────────────┬─────────────┘
                               │
                 ┌─────────────┴─────────────┐
                 ▼                           ▼
          Proactive Routing            Sleep / Wake
          & Handover Decisions          Scheduling

📊 Network & Traffic Modeling

315 Nodes • Heterogeneous 5G • URLLC • eMBB • mMTC • Messaging

Poisson Traffic • Pareto Bursts • Network Slicing • Adaptive QoS Routing

🧠 Intelligent Components

Dual XGBoost Models • Congestion Prediction • Energy-Aware Routing

Admission Control • Sleep/Wake Scheduling • Mobility Prediction

Proactive Handover • Multi-Cell Coordination • Global Congestion Awareness

📈 Validation

Metrics:

Average Latency: 25% lower

Packet Loss: 40% lower

Telemetry Generated: ~1.87M samples

Simulation Runs: ~100

Network Size: 315 nodes

Focus: 5G • NS-3 • XGBoost • QoS Routing • Network Slicing • Energy Efficiency • Mobility Prediction • Handover Optimization • Multi-Cell Coordination

⚡ Pulse Generator Circuit

Designed a delayed clock-pulse circuit where cascaded stages generate progressively delayed clock pulses.

Highlights

• Designed the physical layout in Cadence Virtuoso

• Performed Design Rule Check (DRC)

• Performed Layout Versus Schematic (LVS)

• Targeted applications including microprocessors, DSPs and communication systems

Focus: VLSI • Digital Electronics • Cadence Virtuoso • DRC • LVS

🔴 Laser Communication System

An optical wireless communication project using a laser as the transmission medium.

Highlights

• Designed to transmit text data between computers

• Used Arduino for system implementation

• Explored optical data transmission without conventional wired connections

Focus: Optical Communication • Arduino • Wireless Data Transmission

❤️ Personal Health Monitoring System

A portable monitoring system combining sensors, embedded processing and machine learning.

Highlights

• Arduino collects heart-rate and body-temperature data

• Uses a pulse sensor and LM35

• Displays readings on an OLED

• Triggers alerts for abnormal values

• ESP32 runs a pre-trained ML model for anomaly detection

Focus: Embedded Systems • ESP32 • Arduino • Sensors • Machine Learning

📶 2×2 Microstrip Patch Antenna Array

Designed a 2×2 microstrip patch antenna array using ANSYS HFSS.

Focus areas

• Array configuration

• Element spacing

• Feed-network design

• Directivity and beamforming

• Low-profile wireless communication applications

Focus: RF • Antenna Design • HFSS • Beamforming • Wireless Communication

📊 Hybrid Detection Techniques for 5G MIMO Systems

Research study evaluating QR-assisted Minimum Mean Square Error (QR-MMSE) detection across different MIMO configurations.

Configurations studied

4×4 • 16×16 • 64×64 • 256×256

The study examined scalability and robustness using Bit Error Rate (BER) performance across different Signal-to-Noise Ratio (SNR) conditions.

Focus: 5G • MIMO • QR-MMSE • BER • SNR • Signal Processing

💼 Experience

Chennai Metro Rail Limited — Intern

May 2024 – June 2024

Worked on analysis and documentation of communication-system architecture involving:

Train Radio • PA • CCTV • PIDS • SCADA

Also explored:

Device interoperability

Signal routing

Fail-safe mechanisms

Wired and wireless transmission

Network topologies

Communication protocols and interfaces

Centralized command integration

🎓 Education

B.Tech — Electronics and Communication Engineering
Vellore Institute of Technology, Chennai
2022 – 2026 | CGPA: 8.79 / 10

Senior Secondary (12th Grade) — DAV Public School, Chennai | 91.6%

Secondary (10th Grade) — DAV Public School, Chennai | 91.4%

🏆 Certification

Microsoft AI-102 — Designing and Implementing a Microsoft Azure AI Solution
Completed in 2025


🧠 Current Interests

Embedded Systems · FPGA / Digital Design · Wireless / 5G · VLSI

RF / Antenna Design · DSP / Signal Processing · AI/ML · Hardware-Software Integration

🏀 Beyond Engineering

I have been playing basketball since 2016, including experience with my school team.

Teamwork • Agility • Discipline • Mental Focus • Strategy

🤝 Let's Connect

I'm interested in opportunities involving:

Embedded Systems · FPGA · VLSI · Wireless Communication · 5G · RF/Antenna Design · AI/ML · Hardware-Software Integration

<div align="center">

<a href="mailto:siddeshsundar10@gmail.com">
<img src="https://img.shields.io/badge/Let's%20Connect-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/siddesh-n-1022012b8">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" alt="Footer"/>

</div>

<!-- ===================== END ===================== -->
