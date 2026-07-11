# Astrophysical Page Curve Simulation: Black Hole Entropy Evolution with Exact SI Constants

## Project Overview
This repository provides a high-fidelity academic and numerical simulation of the quantum evaporation process of an astrophysical micro-black hole. Unlike standard oversimplified models, this framework integrates **exact real-world constants (SI units)**, such as the precise speed of light ($c$) and the reduced Planck constant ($\hbar$). Utilizing a 4th-order Runge-Kutta (RK4) numerical solver, the code visually captures the historic conflict between Hawking's semi-classical theory (which claimed information is permanently lost) and modern quantum mechanics (which dictates that information must be preserved), providing a clean validation of the famous **Page Theorem**.

---

## How the Peak of the Curve (The Page Time) is Determined

The peak of this graph, known as the **Page Time ($t_{\text{page}}$)**, is the most critical feature of the simulation. This peak is not derived from a single equation, but rather emerges from the **direct intersection of two entirely different physical behaviors**:

1. **The Ascending Track (Hawking's Coarse-Grained Radiation):** As the black hole evaporates, it continuously ejects particles into the surrounding universe. The more particles that escape, the higher the disorder and entanglement entropy of the outside radiation field ($S_{\text{coarse}}$) becomes. Consequently, this curve climbs monotonically.
2. **The Descending Track (Bekenstein-Hawking Area Bound):** Simultaneously, the black hole shrinks over time. According to fundamental physics, a black hole's maximum capacity to hold information is strictly determined by its event horizon surface area. As the black hole contracts, its internal thermodynamic entropy capacity ($S_{BH}$) continuously drops toward zero.

### The Moment of Inversion
In quantum mechanics, entangled information between two subsystems cannot exceed the capacity of the **smaller** subsystem (known as the quantum bottleneck). Therefore, the true observable entropy of the system is always governed by the minimum function: $\min(S_{\text{coarse}}, S_{BH})$.

* **Before the Peak ($t < t_{\text{page}}$):** The outside radiation field is the smaller subsystem; hence, the total entropy climbs alongside the emitted particles.
* **At the Peak ($t = t_{\text{page}}$):** The entropy of the accumulated radiation exactly balances the remaining storage capacity of the shrinking black hole ($S_{\text{coarse}} = S_{BH}$).
* **After the Peak ($t > t_{\text{page}}$):** The remaining black hole becomes the smaller subsystem. Because it no longer has enough quantum states to sustain high entanglement, the minimum function switches its track. This forces the curve to sharply invert, following the downward trajectory of $S_{BH}$ to zero. This return to zero mathematically proves that all original information is successfully leaked back into our universe rather than being lost forever.

---

## Core Theoretical Equations (SI Framework)

The computational engine simulates the dynamic state-space using exact values for foundational constants: speed of light ($c = 299,792,458 \text{ m/s}$), Newtonian gravitation ($G = 6.6743 \times 10^{-11} \text{ m}^3\text{kg}^{-1}\text{s}^{-2}$), reduced Planck constant ($\hbar = 1.05457 \times 10^{-34} \text{ J s}$), and the electron mass threshold ($m_e = 9.1093 \times 10^{-31} \text{ kg}$).

### 1. Mass Evaporation Kinetics (RK4 Numerical Integration)
The black hole loses mass ($M$) via relativistic particle emission. As it gets hotter, it gains enough thermal energy to emit heavier particles (like electron-positron pairs), causing the evaporation rate to accelerate. This step-like change in the running particle degrees of freedom ($g_*$) is governed by the following differential equation:
$$\frac{dM}{dt} = -\frac{\hbar c^4 g_*(M)}{15360 \pi G^2 M^2}$$

Because of the physical discontinuities introduced by $g_*(M)$, standard analytical integration fails. The code implements a robust **4th-Order Runge-Kutta (RK4)** finite-difference loop to solve for the mass evolution step-by-step.

### 2. Event Horizon Capacity (Bekenstein-Hawking Entropy)
The maximum entropy that the black hole can internally contain based on its geometric surface area, expressed in standard dimensionless thermodynamic units ($S/k_B$):
$$S_{BH}(t) = \frac{4\pi G M(t)^2}{\hbar c}$$

### 3. Total Radiation Field and the Page Bound
The cumulative entropy carried away by the emitted particles, factoring in the $4/3$ relativistic fluid gas pressure coefficient:
$$S_{\text{coarse}}(t) = \frac{16\pi G M_0}{3\hbar c}\left(M_0 - M(t)\right)$$

The true observable fine-grained Von Neumann quantum entropy, which forms our main plotted curve, strictly follows Page's minimum bound:
$$S_{\text{Page}}(t) = \min\left( S_{\text{coarse}}(t), S_{BH}(t) \right)$$

---

## Computational Methodology
* **Numerical Core:** Explicit RK4 integration ensuring high linear stability and preventing overflow arithmetic errors during the final explosive seconds of the black hole's lifespan.
* **Dynamic Visualization:** Leverages `matplotlib.animation` to seamlessly render the real-time running quantum phase changes.
* **Scale Normalization:** Safely rescales extreme real-world physical orders ($\sim 10^{-34}$) into high-fidelity graphical data arrays without mutating the underlying SI equations.
