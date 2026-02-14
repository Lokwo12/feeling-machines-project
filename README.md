# 🧠 Feeling Machines  
## Coupled-Field Recurrent Neural Network for Affective Regulation

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Status](https://img.shields.io/badge/Status-Research_Project-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📄 Abstract

This repository presents a structured and reproducible implementation of a **Coupled-Field Recurrent Neural Network (RNN)** inspired by the *Feeling Machines* framework for affective regulation in dynamical systems.

The architecture integrates a cognitive state with three interacting affective variables:

- **Tension** — mismatch regulation  
- **Valence** — affective stabilization  
- **Energy** — dynamical activation  

Two controlled experimental conditions were designed:

1. Stationary temporal input  
2. Regime-shifting (non-stationary) input  

The experimental results demonstrate that the architecture maintains internal stability despite increasing temporal complexity. This confirms the regulatory role of feedback-coupled affective fields in recurrent dynamical systems.

---

# 1️⃣ Theoretical Background

Adaptive intelligent systems require internal mechanisms capable of regulating mismatch between internal representations and external stimuli.

Within this framework:

- **Tension** reflects internal conflict or prediction mismatch.
- **Valence** counteracts destabilization and promotes stability.
- **Energy** represents the magnitude of internal dynamical activity.

Stability emerges from nonlinear feedback coupling between these affective variables and the cognitive state.

The system is not merely reactive; it self-regulates through internal feedback loops.

---

# 2️⃣ Mathematical Formulation

Let:

- \( x_t \) = cognitive state  
- \( T_t \) = tension  
- \( V_t \) = valence  
- \( E_t \) = energy  
- \( u_t \) = external input  

---

### Cognitive State Update

\[
x_{t+1} = \tanh(W_x x_t + W_u u_t - \alpha T_t + \beta V_t)
\]

The cognitive state integrates:

- Recurrent memory
- External stimulus
- Inhibitory feedback from tension
- Stabilizing feedback from valence

---

### Tension Dynamics

\[
T_{t+1} = \gamma T_t + \lambda |u_t - x_t|
\]

Tension increases with mismatch between input and internal state and decays over time.

---

### Valence Dynamics

\[
V_{t+1} = \eta V_t + \delta (1 - T_t)
\]

Valence increases when tension decreases, acting as a stabilizing mechanism.

---

### Energy Dynamics

\[
E_{t+1} = \rho E_t + \kappa |x_{t+1} - x_t|
\]

Energy reflects the magnitude of dynamical state change.

---

# 3️⃣ Architecture Overview

```mermaid
flowchart TD
    U[External Input u_t] --> X[Cognitive State x_t]
    X --> T[Tension T_t]
    X --> E[Energy E_t]
    T --> X
    V[Valence V_t] --> X
    T --> V
