### AI-Based Safe & Sustainable Traffic Signal

### 1. Project Overview

### Description:
This project implements an AI-driven traffic signal control system using Deep Reinforcement Learning (DDQN + PER). 
The system dynamically optimizes traffic signal timings at intersections to reduce congestion, improve road safety, and promote sustainability.

### Key Features:

Real-time adaptive traffic signal control

Vehicle counting and lane density estimation

Reward-based optimization using DDQN + PER

CO₂ emission estimation for environmental impact

Scalable for multi-intersection smart city applications

### 2. Problem Statement
Urban traffic congestion, accidents, and environmental pollution are major challenges due to fixed-timing traffic signals.
Conventional systems fail to adapt to real-time traffic variations. This project aims to optimize traffic flow dynamically using AI and reinforcement learning.

### 3. Project Modules
### Module 1: Data Collection & Preprocessing
Collect traffic data from sensors, cameras, and IoT devices.

Preprocess data: clean, normalize, encode signal states.

Feature engineering: lane density, queue length, average waiting time.

Split dataset into training, validation, and testing sets.

### Module 2: Model Training
Uses DDQN + Prioritized Experience Replay (PER).

Environment: SUMO + TraCI simulation.

State: lane densities, queue lengths, current signal phases.

Action: green light durations per lane.

Reward: minimizes waiting time & congestion.

### Module 3: Real-Time Prediction
Predict optimal signal timings based on live traffic data.

Continuous feedback loop: adapts to traffic changes.

Evaluates performance metrics: waiting time, queue length, lane utilization, CO₂ emissions.

### 4. Algorithms
### Traffic Density Estimation
Count vehicles per lane using sensors or camera feeds.

Normalize counts to 0–1 scale to represent lane density.

### DDQN + PER
Online network selects actions (green light durations).

Target network stabilizes Q-values to reduce overestimation.

Prioritized experience replay stores informative experiences for faster convergence.

### Real-Time Execution
Dynamically apply green, yellow, and red durations per lane.

Update state and reward continuously to improve traffic flow.

### 5. Implementation
Language: Python

Libraries: numpy, pandas, random, datetime, csv, time

Simulation: SUMO + TraCI

Logging: CSV for traffic data and performance metrics

### Sample Code:
```
def ai_traffic_controller():
    # Decision logic based on vehicle count and emergency
    ...
    return decision
```
### Logging Example:
```
def log_to_cloud(data):
    with open("traffic_ai_log.csv", "a", newline="") as file:
        ...
```

### 6. Results
Significant reduction in average waiting time and queue length.

Improved road safety and traffic flow.

Reduced CO₂ emissions and fuel consumption.

Demonstrates adaptive and sustainable traffic management.

### 7. Future Work
Extend to multi-intersection coordination.

Integrate emergency vehicle priority, pedestrian demand, weather conditions, and accident detection.

Deploy using real-time IoT, GPS, and smart camera data.

Implement edge computing for lower latency.

Explore advanced RL models and adaptive reward functions.

### 8. SDG Alignment
SDG 3: Good Health & Well-being – safer roads, cleaner air

SDG 7: Clean Energy – reduced fuel consumption

SDG 11: Sustainable Cities – efficient urban mobility

SDG 13: Climate Action – lower CO₂ emissions

Supports SDG 8, 12 & 17 indirectly – productivity, resource efficiency, and collaboration

### 9. Conclusion
The AI-based traffic signal system optimizes traffic flow in real-time, reduces congestion, improves safety, and contributes to sustainability. 
Scalable and flexible, the system is suitable for smart city implementation.
