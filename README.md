# Decentralized Multi-Agent Control

**Connor Hill | Texas A&M University | CSCE 635 – Artificial Intelligence for Robotics**

## Project Overview

This project explores risk-aware decentralized control for autonomous multi-agent systems operating under uncertainty.

I implemented a decentralized control framework that enables multiple autonomous agents to coordinate their movements, dynamically distribute collision avoidance responsibilities, and navigate toward their individual objectives.

The framework incorporates mathematical optimization, probabilistic risk estimation, and control barrier functions to address collision avoidance in dynamic environments.

Two simulation scenarios were developed to evaluate the controller's behavior and performance.

- Highway ramp merging involving three autonomous vehicles.
- Position swapping involving six autonomous agents.

## Technologies Used

- Python
- NumPy
- SciPy
- CVXPY
- Matplotlib
- OSQP
- SCS
- Jupyter Notebook
- FFmpeg

## Technical Concepts

- Artificial Intelligence for Robotics
- Decentralized Multi-Agent Systems
- Autonomous Navigation
- Control Barrier Functions (CBFs)
- Conditional Value at Risk (CVaR)
- Dynamic Responsibility Allocation
- Quadratic Programming
- Constrained Optimization
- Probabilistic Risk Assessment
- Collision Avoidance
- Computational Simulation

## Research Background

This project implements a simplified reproduction of the following research paper.

**Risk-Aware Safe Control for Decentralized Multi-Agent Systems via Dynamic Responsibility Allocation**

- **Authors:** Yiwei Lyu, Wenhao Luo, and John M. Dolan
- **Conference:** IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)
- **Year:** 2023

The objective was to reproduce the underlying mathematical framework, implement its control algorithms, and evaluate their behavior through simulated multi-agent interactions.

## Control Framework

### 1. Conditional Value at Risk

Conditional Value at Risk (CVaR) is used to estimate the severity of potential outcomes under uncertainty.

The implementation uses sampled uncertainty values to estimate risk associated with interactions between neighboring agents.

### 2. Pairwise Safety Functions

A pairwise safety function evaluates the separation between two agents relative to a specified safety distance.

These functions provide the mathematical foundation for constructing collision avoidance constraints.

### 3. Risk Assessment

Each agent evaluates potential safety losses associated with its neighboring agents.

These individual risk estimates are aggregated to determine the agent's overall risk exposure.

### 4. Dynamic Responsibility Allocation

Collision avoidance responsibilities are dynamically distributed between interacting agents according to their estimated risk.

This allows the controller to adjust how much responsibility each agent assumes during an interaction.

### 5. Decentralized Control Optimization

Each agent independently solves a constrained optimization problem to determine an appropriate control action.

The optimization objective minimizes deviation from the agent's nominal control input while satisfying applicable safety and control constraints.

Quadratic programming is implemented using CVXPY with OSQP and SCS as supported solvers.

## Experimental Scenarios

### Scenario 1 — Autonomous Highway Ramp Merging

Three autonomous vehicles navigate a simulated highway merging environment.

The controller must coordinate vehicle movements while accounting for safety constraints and uncertainty.

The simulation evaluates vehicle trajectories, pairwise distances, and individual risk exposure.

#### Vehicle Trajectories

![Ramp Merging Trajectories](results/scenario1_trajectories.png)

#### Pairwise Vehicle Distances

![Pairwise Distances](results/scenario1_pairwise_distances.png)

#### Individual Risk Assessment

![Risk Assessment](results/scenario1_risks.png)

#### Performance Across 50 Trials

The ramp merging experiment is repeated across 50 trials using sampled initial conditions to investigate controller behavior across different starting configurations.

![50 Trial Distance Results](results/scenario1_50_trial_distances.png)

### Scenario 2 — Multi-Agent Position Swapping

Six autonomous agents navigate toward assigned goal positions while interacting with one another.

This scenario evaluates the coordination challenges that arise when multiple agents must navigate through a shared environment.

Two controller configurations are compared.

- A baseline controller without risk-aware responsibility allocation.
- A risk-aware decentralized controller with dynamic responsibility allocation.

#### Baseline Controller

![Baseline Controller](results/scenario2_baseline_trajectory.png)

#### Risk-Aware Decentralized Controller

![Risk-Aware Controller](results/scenario2_risk_aware_trajectory.png)

#### Simulation Animation

[Watch the Multi-Agent Position Swapping Simulation](results/scenario2_risk_aware_animation.mp4)

## Repository Structure

```text
decentralized-multi-agent-control/
├── project_code/
│   ├── AI_Robotics_Project.ipynb
│   └── ai_robotics_project.py
├── results/
│   ├── scenario1_50_trial_distances.png
│   ├── scenario1_trajectories.png
│   ├── scenario1_pairwise_distances.png
│   ├── scenario1_risks.png
│   ├── scenario2_risk_aware_trajectory.png
│   ├── scenario2_baseline_trajectory.png
│   └── scenario2_risk_aware_animation.mp4
├── AI_Robotics_Project_Report.pdf
├── requirements.txt
└── README.md
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/connorh3333/decentralized-multi-agent-control.git
cd decentralized-multi-agent-control
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment on Windows PowerShell.

```powershell
.\.venv\Scripts\Activate.ps1
```

Activate the virtual environment on macOS or Linux.

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

FFmpeg must also be installed and available on your system PATH to generate MP4 animations.

## Running the Project

### Option 1 — Python Script

From the repository's root directory, run the following command.

```bash
python project_code/ai_robotics_project.py
```

The script executes both experimental scenarios and generates the corresponding plots and animation in the `results/` directory.

Running the script may overwrite existing simulation outputs.

### Option 2 — Jupyter Notebook

Open the following notebook using Google Colab, Jupyter Notebook, or a compatible development environment.

[AI Robotics Project Notebook](project_code/AI_Robotics_Project.ipynb)

Execute the notebook cells sequentially after installing the required dependencies.

## Project Report

The accompanying research report provides additional information about the mathematical framework, implementation, experimental methodology, and results.

[View the Complete Project Report](AI_Robotics_Project_Report.pdf)

## Limitations

This project is a simplified reproduction of the original research framework.

The following implementation considerations should be taken into account.

- The simulation environments simplify the original experimental scenarios.
- Safety radii and uncertainty parameters may differ from the original research.
- CVaR is approximated using a finite number of random samples.
- Scenario 2 incorporates a right-hand sidestep heuristic to reduce deadlock.
- Random sampling may produce differences between simulation runs.
- The simulations do not establish safety guarantees for real-world deployment.

## Future Improvements

- Evaluate the controller with larger numbers of autonomous agents.
- Investigate alternative responsibility allocation strategies.
- Improve computational efficiency during optimization.
- Introduce dynamic obstacles and more complex environments.
- Evaluate performance under different uncertainty distributions.
- Investigate reinforcement learning approaches for decentralized coordination.
- Compare controller performance using additional quantitative safety metrics.

## Skills Demonstrated

- Autonomous agent development
- Multi-agent coordination
- Mathematical modeling
- Constrained optimization
- Numerical simulation
- Probabilistic risk assessment
- Research paper implementation
- Algorithm development
- Experimental analysis
- Data visualization

## Author

**Connor Hill**

Graduate Student  
Texas A&M University

- [GitHub Profile](https://github.com/connorh3333)

## Academic Background

This project was developed as part of CSCE 635 – Artificial Intelligence for Robotics at Texas A&M University.
