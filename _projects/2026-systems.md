---
layout: project
title: "ROLL Models: Sphero Feedback Controller"
description: "MAE 3260 - System Dynamics"
technologies: [MATLAB, Control System Toolbox, PID Control]
image: "/assets/images/sphero-open-vs-closed.png"
---
<style>
table { border-collapse: collapse; margin: 1.2em auto; }
th, td { border: 1px solid #cfd4dc; padding: 8px 14px; text-align: left; }
th { background: #eef1f5; font-weight: 700; }
tr:nth-child(even) td { background: #f8f9fb; }
.eq { background: #f8f9fb; border: 1px solid #cfd4dc; border-radius: 6px; padding: 0.8em 1.2em; margin: 1em auto; max-width: 600px; text-align: center; font-family: "Cambria Math", "Times New Roman", serif; font-size: 1.1em; line-height: 1.8; }
</style>

## Table of Contents
- [Overview](#overview) — Project background and my role
- [Open vs Closed Loop](#open-vs-closed-loop) — How the Sphero is controlled
- [Choosing a Controller](#choosing-a-controller) — Design requirements and why PID
- [Tuning the Controller](#tuning-the-controller) — Pole placement to find the PID gains
- [Results](#results) — Open vs closed loop comparison
- [References](#references)

# Overview

For our MAE 3260 final group project, **ROLL Models: A Well-ROUNDED Approach to Control**, my team dissected a Sphero SPRK+, a spherical robot driven by an internal two-wheeled carriage that hangs like a pendulum inside the shell. As a group, we modeled the motor, built a linearized state-space model of the rolling dynamics, analyzed the open-loop step and frequency response, and designed a feedback controller.

| Team Member | Role |
|---|---|
| Kyler Lin | Dissected the Sphero, studied the drivetrain and took measurements |
| Jacquelyn Monahan | Derived the governing equations, transfer functions and state-space model |
| Swati Sriram | Built the MATLAB model and analyzed the open-loop step and frequency response |
| **Felicity Wu (me)** | **Designed a feedback controller and tested command following and disturbance rejection** |

**Concepts used:** state-space modeling, linearization, transfer functions, Bode plot analysis, PID control

---

# Open vs Closed Loop

Up to this point, our team had been looking at the open-loop system, which shows how the Sphero behaves with no feedback. In my section, I added a feedback controller to the open-loop model to create a closed-loop system. Based on our research, the Sphero can be controlled in two ways:

1. Programming commands that set the roll speed, heading (in degrees), and duration
2. Controller mode, using an on-screen joystick in the Sphero Play app

![Sphero Play Controller App]({{ "/assets/images/sphero-joystick.png" | relative_url }}){: style="max-width:100%; width:300px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Sphero Play Controller App</p>

In both modes, the Sphero is open-loop for position. The programming commands only set speed, heading, and time, so the distance traveled is never measured or corrected. In controller mode, the joystick only sets the direction, so the Sphero doesn't know where the user wants it to end up and can't correct for it. Instead, the feedback comes from the user, who watches the Sphero and steers it in real time.

However, the **velocity** of the Sphero can be modeled as a closed-loop system. The Sphero has motor encoders that measure how fast and how far the wheels have turned, and an IMU on the circuit board that measures the orientation and carriage tilt.

---

# Choosing a Controller

To decide what type of feedback controller to use, I first set design requirements for a step change in the commanded speed:

| Requirement | Target |
|---|---|
| Maximum overshoot | < 5% |
| 2% settling time | < 3 s |

Since the Sphero controls speed and not position, the goal is for the speed to reach its target smoothly, without the carriage wobble seen in the open-loop model. Using the open-loop simulation results (a 0.1 V step gives a steady-state speed of 0.0279 m/s, with dominant poles at ω<sub>n</sub> = 7.43 rad/s and ζ = 0.125), I approximated the transfer function from motor voltage to speed as a second-order system:

<div class="eq">
DC gain = V<sub>ss</sub> / V<sub>in</sub> = 0.0279 / 0.1 = 0.279<br>
ω<sub>n</sub>² = 7.43² = 55.2 &nbsp;&nbsp;&nbsp; 2ζω<sub>n</sub> = 2(0.125)(7.43) = 1.86<br>
Numerator = 0.279 × 55.2 = 15.4<br><br>
<strong>G(s) = V(s) / V<sub>in</sub>(s) ≈ 15.4 / (s² + 1.86s + 55.2)</strong>
</div>

Then I compared the three main controllers we learned:

1. **P (proportional):** applies more voltage the further the speed is from its target. The downside is that it leaves some steady-state speed error and can't hold speed when there's a disturbance, like a slope.
2. **Adding I (integral):** builds up effort whenever the commanded and measured speeds don't match, so the error eventually goes to zero, even with a disturbance. The downside is that integration alone makes the carriage wobble worse because it overshoots.
3. **Adding D (derivative):** reacts to how fast the speed is changing, which damps the wobble added by the I term.

All three terms help the system meet the design requirements, so I chose a **PID controller**.

---

# Tuning the Controller

I found the PID gains by pole placement: choosing where the closed-loop poles should be, then solving for the gains that put them there. The poles decide how the response behaves, including how fast it is and how much it oscillates.

**Closed-loop characteristic equation:**

<div class="eq">
C(s) = (K<sub>d</sub>s² + K<sub>p</sub>s + K<sub>i</sub>) / s<br><br>
1 + C(s)G(s) = 0<br><br>
s³ + (1.86 + 15.4K<sub>d</sub>)s² + (55.2 + 15.4K<sub>p</sub>)s + 15.4K<sub>i</sub> = 0
</div>

**Desired poles:** I chose ζ = 0.8 to keep overshoot below 5% (which needs ζ ≥ 0.7), ω<sub>n</sub> = 4 rad/s for a fast response, and a third pole at s = −12 so that it dies out quickly.

<div class="eq">
(s² + 2ζω<sub>n</sub>s + ω<sub>n</sub>²)(s + 12) = (s² + 6.4s + 16)(s + 12)<br>
= s³ + 18.4s² + 92.8s + 192
</div>

**Matching coefficients:**

<div class="eq">
1.86 + 15.4K<sub>d</sub> = 18.4 &nbsp;→&nbsp; <strong>K<sub>d</sub> = 1.07</strong><br>
55.2 + 15.4K<sub>p</sub> = 92.8 &nbsp;→&nbsp; <strong>K<sub>p</sub> = 2.44</strong><br>
15.4K<sub>i</sub> = 192 &nbsp;→&nbsp; <strong>K<sub>i</sub> = 12.5</strong>
</div>

---

# Results

![Open vs Closed Loop Response]({{ "/assets/images/sphero-open-vs-closed.png" | relative_url }}){: style="max-width:100%; width:600px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Open vs Closed Loop: Position, Velocity and Carriage Angle</p>

| | Open Loop (0.1 V step) | PID Speed Control |
|---|---|---|
| Velocity overshoot | 59.3% | < 5% (smooth rise) |
| Settling time | 3.94 s | 1.4 s |
| Carriage swing | −4° to +3° | ≈ 2° lean, then upright |

Compared to the open loop, the PID-controlled Sphero speed rises smoothly and settles in 1.4 s, meeting both design requirements. The carriage only leans about 2° before returning to upright, instead of swinging between −4° and +3°, which means the controller damped out the wobble we saw in the open-loop model.

---

# References

[1] "Sphero SPRK+ User Manual," Manuals+. [Online]. Available: https://manuals.plus/asin/B01GZ1S7OS. [Accessed: Dec. 7, 2026].

[2] Sphero, "Movements," Sphero Edu JavaScript Wiki. [Online]. Available: https://sites.google.com/sphero.com/sphero-edu-javascript-wiki/movement. [Accessed: Dec. 7, 2026].
