# 6-DOF Fixed-Wing Aircraft Flight Dynamics Simulation

![MATLAB](https://img.shields.io/badge/MATLAB-R2024b-orange) ![Simulink](https://img.shields.io/badge/Simulink-6--DOF%20nonlinear-blue) ![Simulink Control Design](https://img.shields.io/badge/Simulink%20Control%20Design-trim%20%26%20linearize-lightgrey)

A full-envelope, six-degree-of-freedom (6-DOF) nonlinear simulation of a fixed-wing aircraft, built in MATLAB and Simulink. The model trims the aircraft for steady flight, linearises it about that trim point, and extracts the longitudinal and lateral-directional dynamic modes that define its handling qualities. Nonlinear doublet simulations then confirm the modes in the time domain.

![Top-level Simulink model](results/figures/Dynamics_simulink_model.png)

## Highlights

- Modular model: **Atmosphere**, **Aerodynamics**, **Propulsion** and **Equations of Motion** subsystems in a closed loop
- Automated **trim** with Simulink Control Design (`operspec` / `findop`) at any mass, CG, altitude and calibrated airspeed
- **Linearisation** and **modal analysis** of short period, phugoid, Dutch roll, roll subsidence and spiral modes
- **Elevator and rudder doublet** simulations on the full nonlinear model to check the linear results
- Fully parameterised: 30+ aerodynamic derivatives, mass properties and the inertia tensor live in one initialisation script

## Repository structure

```
model/
  ACFT.slx               Top-level aircraft model
  Aerodynamic.slx        Aerodynamic force and moment build-up (library)
  Atmospheric.slx        Atmosphere, air data, alpha and beta (library)
  Propulsion.slx         Thrust model with thrust-line and CG offsets (library)
  EqM.slx                6-DOF equations of motion (library)
  initACFT_high.m        Aircraft data set used for the high-speed case
  initACFT_low.m         Aircraft data set used for the low-speed case
  trim_input.m           Trim condition and operating-point search
  Dyn_Modes.m            Linearisation and dynamic mode analysis
  sim_elev.m             Elevator doublet simulation and plots
  sim_rud1.m             Rudder doublet simulation and plots
  matching/              Flight-test matching scripts and data (see READ_ME.txt)
results/
  figures/               Subsystem diagrams, mode table and time responses (PNG)
  matlab_figures/        Original MATLAB .fig files of the doublet responses
```

## Requirements

- MATLAB and Simulink (the model was last saved in **R2024b**)
- **Simulink Control Design** for `operspec`, `findop` and `linearize`

## How to run

Open MATLAB in the `model` folder, then run the scripts in this order:

1. `initACFT_high` (or `initACFT_low`) to load the aircraft data into the workspace.
2. Edit the **INPUT DATA** block at the top of `trim_input.m` (mass, CG, altitude, KCAS, flight path angle, bank angle, throttle), then run `trim_input`. It returns the trimmed operating point `opreport`.
3. `Dyn_Modes` to linearise the model about `opreport` and print the frequency, damping and time constants of each mode.
4. `sim_elev` or `sim_rud1` to fly a 100 s nonlinear simulation with a ±5° elevator or rudder doublet from the trimmed state and plot the response.

## Model architecture

| Subsystem | What it does |
| --- | --- |
| Atmosphere | Air density, speed of sound, Mach number, calibrated and true airspeed, angle of attack (α), sideslip (β) and α-rate from the aircraft state and wind inputs |
| Aerodynamics | Lift, drag and side-force coefficients and rolling, pitching and yawing moment coefficients from α, β, body rates and control deflections, with moments transferred to the actual CG |
| Propulsion | Thrust as a function of throttle, airspeed and air density, including the thrust-line angle and engine offset from the CG |
| Equations of Motion | Sums all forces and moments and integrates body velocities, body rates, Euler angles and position using the full inertia tensor; also outputs load factors, flight path angle and ground track |

<p float="left">
  <img src="results/figures/Atmosphere_subsystem.png" width="49%" />
  <img src="results/figures/Aerodynamic_subsystem.png" width="49%" />
</p>
<p float="left">
  <img src="results/figures/Propulsion_subsystem.png" width="49%" />
  <img src="results/figures/EqM_subsystem.png" width="49%" />
</p>

## Aircraft data

| Parameter | Value |
| --- | --- |
| Wing area | 45 m² |
| Wing span | 21 m |
| Mean aerodynamic chord | 2.5 m |
| Maximum thrust | 80 kN |
| Inertia (Ixx / Iyy / Izz / Ixz) | 100,000 / 230,000 / 280,000 / 23,000 kg·m² |

## Results

### Dynamic modes (high-speed trim: 250 KCAS, 25,000 ft)

![Dynamic modes](results/figures/Dynamic_modes.png)

| Mode | Frequency (rad/s) | Damping ratio | Comment |
| --- | --- | --- | --- |
| Short period | 2.58 | 0.32 | Stable, well-damped pitch response |
| Phugoid | 0.090 | 0.033 | Stable, lightly damped speed and altitude oscillation |
| Dutch roll | 2.08 | 0.14 | Stable, lightly damped yaw-roll oscillation |
| Roll subsidence | n/a | n/a | Very fast, time to half ≈ 0.03 s |
| Spiral | n/a | n/a | Slightly unstable, time to double ≈ 139 s |

### Elevator doublet at low speed (~150 KCAS, 20,000 ft)

![Low-speed elevator doublet](results/figures/Low_speed_elevator_sim.png)

The short period is excited sharply (α swings by about 12°, pitch rate by about ±10°/s, load factor peaks near 1.7 g) and settles within about 5 s. A lightly damped phugoid remains: about ±3.5 kt and ±80 ft with a period of roughly 50 s.

### Rudder doublet at high speed (250 KCAS, 25,000 ft)

![High-speed rudder doublet](results/figures/Hi_speed_rud_sim.png)

Sideslip, yaw rate and roll rate oscillate together with a period of about 3 s, matching the predicted Dutch roll frequency, and die out in about 15 s. The rudder also produces about 5° of bank through dihedral effect. Bank angle stays near zero over 100 s, consistent with a slow spiral mode.

**Conclusion:** the nonlinear time responses agree with the linearised modal analysis, so the model is ready to be used for flight control law design, stability augmentation and control surface sizing.

## Author

**Moram Divyagnan** · [LinkedIn](http://www.linkedin.com/in/divyagnan-moram)
