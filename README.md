# Low-Power-RTL-to-GDSII-ASIC-Design-for-Edge-AI-Inference


📌 Project Overview

This project presents the design, implementation, and analysis of a low-power ASIC accelerator intended for edge-AI inference workloads. The primary objective is to explore power–performance–area (PPA) optimization through a complete RTL-to-GDSII VLSI design flow, emphasizing low-power techniques and timing closure in deep-submicron CMOS technologies.

Edge devices impose strict constraints on energy efficiency, latency, and silicon area. This work addresses these constraints by combining architecture-level design decisions with physical-design-aware optimizations, resulting in a realistic and industry-aligned ASIC implementation.

🎯 Objectives

Design synthesizable Verilog RTL for compute-intensive AI kernels

Implement a full RTL-to-GDSII ASIC flow

Apply low-power design techniques to reduce dynamic and leakage power

Achieve timing closure under realistic PVT constraints

Perform quantitative PPA analysis and trade-off evaluation

🧠 Design Motivation

Traditional edge-AI deployments rely on general-purpose processors, which are often inefficient for repetitive arithmetic operations such as MAC, accumulation, and activation functions. ASIC acceleration offers:

Significantly lower energy per operation

Deterministic latency

Optimized silicon utilization

This project demonstrates how custom hardware acceleration, combined with power-aware physical design, can substantially improve edge-AI efficiency.

🏗️ Architecture Description

The accelerator is composed of:

Compute Core: Optimized arithmetic units (MAC-centric datapath)

Control Logic: FSM-based scheduling and data orchestration

Memory Interface: Register-based input/output buffering

Clock & Power Domains: Designed for clock gating and low-power operation

The architecture is modular, allowing easy scaling and future integration into a SoC or RISC-V-based system.

🛠️ Tools & Technologies

HDL: Verilog

Simulation: Functional and post-synthesis simulation

Synthesis: Power-aware logic synthesis

Physical Design:

Floorplanning & power planning

Clock Tree Synthesis (CTS)

Placement & Routing

Sign-off Analysis:

Static Timing Analysis (STA)

Power analysis

Design Rule Check (DRC)

Layout vs Schematic (LVS)

Technology: Generic deep-submicron CMOS PDK

🔄 Complete RTL-to-GDSII Design Flow
Specification & Architecture Design
              ↓
RTL Coding (Verilog)
              ↓
Functional Simulation & Verification
              ↓
Logic Synthesis (Power-Aware)
              ↓
Floorplanning & Power Planning
              ↓
Clock Tree Synthesis (CTS)
              ↓
Placement & Routing
              ↓
Static Timing Analysis (STA)
              ↓
Timing Closure & Optimization
              ↓
DRC / LVS Verification
              ↓
Final GDSII Generation
              ↓
PPA Evaluation & Reporting

🔬 Low-Power Techniques Implemented

Clock Gating to reduce unnecessary switching activity

Multi-Vt Cell Optimization for leakage power reduction

Power-Aware Synthesis Constraints

Timing-Driven Placement and Routing

Controlled frequency and voltage trade-off analysis

📊 PPA Analysis & Results

Achieved timing closure at target clock frequency

Observed measurable dynamic power reduction using clock gating

Identified critical paths and optimized them using buffering and sizing

Demonstrated clear trade-offs between performance scaling and power consumption


🚀 Future Enhancements

Integration as a coprocessor in a RISC-V SoC

Support for multiple AI kernels

Exploration of advanced technology nodes

Addition of DVFS and power gating strategies

👤 Author

Adinath M
UG Scholar – VLSI Design & Technology
Rajalakshmi Institute of Technology, Chennai
