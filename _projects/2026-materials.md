---
layout: project
title: "Torque Wrench Design"
math: true
description: "MAE 3270 - Mechanics of Engineering Materials"
technologies: [MATLAB, Autodesk Fusion, ANSYS, Granta EduPack]
image: "/assets/images/torque-wrench-cad.png"
---
<style>
table { border-collapse: collapse; margin: 1.2em auto; }
th, td { border: 1px solid #cfd4dc; padding: 8px 14px; text-align: left; }
th { background: #eef1f5; font-weight: 700; }
tr:nth-child(even) td { background: #f8f9fb; }
details { border: 1px solid #cfd4dc; border-radius: 6px; padding: 0.6em 1em; margin: 0.8em 0; }
details[open] summary { margin-bottom: 0.6em; }
summary { cursor: pointer; }
</style>

## Table of Contents
- [Overview](#overview) — Project goals and design requirements
- [Baseline Design](#baseline-design) — Hand calculations and FEM of the provided M42 steel design
- [My Design](#my-design) — Material selection, CAD, and FEM of my improved design
- [Reflection](#reflection) — Next steps and lifelong learning
- [MATLAB Code](#matlab-code) — Hand calculation script

# Overview

For the final MAE 3270 project, we were tasked to design a non-ratcheting, 3/8 inch drive horizontally indicating torque wrench rated for 600 in-lbf. Some skills used for this project are ANSYS, hand calculations, and CAD.

First, I did hand calculations to find a material and geometry that meets the following requirements:

- Attain a deflection of at least **1 inch** at the rated torque of 600 in-lbf
- Safety factor of **X<sub>o</sub> = 2** for yield or brittle failure
- Safety factor of **X<sub>K</sub> = 2** for crack growth from an assumed crack of depth 0.04 in (1 mm)
- Fatigue stress safety factor of **X<sub>S</sub> = 1.5** for a fully reversed torque of ±600 in-lbf for 10⁵ cycles

---

# Baseline Design

## Results

### Hand Calculations

First, I did the hand calculations for the baseline design, which was an M42 steel handle with dimensions L = 16 in, h = 0.45 in and b = 0.5 in. I solved for the maximum normal stress and load point deflection using a MATLAB script:

![Baseline MATLAB Output]({{ "/assets/images/baseline-matlab-output.png" | relative_url }}){: style="max-width:100%; width:500px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Baseline Hand Calculation Results</p>

As seen in the results, the baseline fails in deflection and in the safety factor for crack growth. The notable results are:

- **Load point deflection:** 0.421 in
- **Max normal stress:** 35.56 ksi

### FEM (ANSYS)

To analyze further, I imported the baseline model into ANSYS. The upper 0.4 in of the drive was fixed, and a lateral force of P = 600/16 = 37.5 lbf was applied at L = 16 in.

![Baseline Normal Stress]({{ "/assets/images/baseline-fem-stress.png" | relative_url }}){: style="max-width:100%; width:700px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Baseline Normal Stress (X Axis) with Probes Along the Handle</p>

![Baseline Total Deformation]({{ "/assets/images/baseline-fem-deformation.png" | relative_url }}){: style="max-width:100%; width:700px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Baseline Total Deformation</p>

| | Hand Calculation | FEM | Difference |
|---|---|---|---|
| Max normal stress (anywhere) | 35.56 ksi | 73.8 ksi / −71.2 ksi | +108% |
| Normal stress along handle (x ≈ 0.4 in) | 34.7 ksi | 34.9 ksi | ≈ 1% |
| Load point deflection | 0.421 in | 0.465 in | +10.4% |

## Questions

**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

The hand calculation gives a maximum normal stress of 35.56 ksi, while the FEM maximum normal stress is 73.8 ksi in tension and −71.2 ksi in compression, which is approximately twice as large. However, this makes sense, as these peaks occur at the corners where the drive meets the handle. Beam theory simplifies the problem by treating the handle as a uniform beam built into a rigid wall, so it misses this stress concentration. Away from the corner, the FEM results are within a reasonable range of the hand calculations. About 0.4 in from the drive center, the FEM gives 34.9 ksi, compared with 34.7 ksi from $$\sigma = \frac{6P(L-x)}{bh^2}$$, a difference of about 1%. Moving along the handle, the FEM stress decreases (34.9 → 34.0 → 33.3 ksi) as the bending moment decreases, which aligns with what we would expect.

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

The FEM load point deflection of 0.465 in is about 10% higher than the hand calculation value of 0.421 in. The hand calculation assumes the handle is perfectly clamped at the drive center, with zero rotation at the root. In the FEM, only the upper 0.4 in of the drive is fixed, so the lower part of the drive and the handle material around it deform locally, leading to a larger displacement.

---

# My Design

My final design is a **15-5PH stainless steel (H1025)** handle with **L = 22 in, h = 0.425 in and b = 0.45 in**.

## CAD Model

![CAD Model with Key Dimensions]({{ "/assets/images/torque-wrench-cad.png" | relative_url }}){: style="max-width:100%; width:700px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">CAD Model with Key Dimensions</p>

## Material Selection

To choose my material, I started with the baseline to see why it failed. The M42 steel only deflected 0.421 in and had a crack-growth safety factor of 1.06 because of its low fracture toughness. Since

$$\delta = \frac{2\sigma L^2}{3Eh}$$

and the stress doesn't depend on L, I knew I needed a tougher material with a high allowable stress compared to its stiffness, and that I could lengthen the handle to get more deflection without raising the stress.

Using Granta, I looked for a material that also had good corrosion resistance, recyclability, low cost and decent machinability. I chose 15-5PH stainless steel in the H1025 condition. It has high fracture toughness, excellent corrosion resistance and a low price, and it's recyclable. With this material, fatigue became the limiting requirement instead of crack growth. I put the properties into my MATLAB script and iterated the dimensions, ending with L = 22 in, h = 0.425 in and b = 0.45 in.

The relevant mechanical properties from Granta are listed below (conservative ends of each range):

| Property | Value |
|---|---|
| Young's Modulus, E | 30 × 10⁶ psi |
| Poisson's Ratio, ν | 0.275 |
| Yield Strength | 143 ksi |
| Fracture Toughness, K<sub>IC</sub> | 90.2 ksi√in |
| Fatigue Strength (10⁵ cycles, R = −1) | 73 ksi (lower bound of Granta S-N curve) |
| Density | 0.283 lb/in³ |

![Granta S-N Curve for 15-5PH H1025]({{ "/assets/images/granta-sn-curve.png" | relative_url }}){: style="max-width:100%; width:600px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Granta Fatigue Strength Model for 15-5PH H1025</p>

![Final Design MATLAB Output]({{ "/assets/images/final-matlab-output.png" | relative_url }}){: style="max-width:100%; width:500px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Final Design Hand Calculation Results</p>

| Requirement | Baseline | My Design | Required |
|---|---|---|---|
| Load point deflection | 0.421 in ✗ | 1.121 in ✓ | ≥ 1 in |
| Max normal stress | 35.56 ksi | 44.29 ksi | — |
| Strength safety factor | 10.41 ✓ | 3.23 ✓ | ≥ 2 |
| Crack growth safety factor | 1.06 ✗ | 5.13 ✓ | ≥ 2 |
| Fatigue safety factor | 4.22 ✓ | 1.65 ✓ | ≥ 1.5 |

## Loads and Boundary Conditions

![Loads and Boundary Conditions]({{ "/assets/images/final-fem-loads-bcs.png" | relative_url }}){: style="max-width:100%; width:700px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Loads and Boundary Conditions</p>

- **Fixed support:** zero displacement on the upper 0.4 in of the drive
- **Force:** P = 600/22 = 27.27 lbf applied laterally on the end face of the handle, 22 in from the drive center

## FEM Results


![Loads and Boundary Conditions]({{ "/assets/images/final-fem-loads-bcs.png" | relative_url }}){: style="max-width:100%; width:700px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Loads and Boundary Conditions</p>
 
- **Fixed support:** zero displacement on the upper 0.4 in of the drive
- **Force:** P = 600/22 = 27.27 lbf applied laterally on the end face of the handle, 22 in from the drive center
 
## FEM Results
 
![Final Design Normal Stress]({{ "/assets/images/final-fem-stress.png" | relative_url }}){: style="max-width:100%; width:700px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Normal Stress Contour of Final Design</p>
 
![Final Design Total Deformation]({{ "/assets/images/final-fem-deformation.png" | relative_url }}){: style="max-width:100%; width:700px; height:auto; display:block; margin:0 auto;"}
<p style="text-align:center; font-style:italic;">Total Deformation of Final Design</p>
 
| | Hand Calculation | FEM | Difference |
|---|---|---|---|
| Max normal stress (anywhere) | 44.29 ksi | 97.5 ksi / −88.3 ksi | +120% |
| Normal stress along handle (x ≈ 0.5 in) | 43.3 ksi | 43.3 ksi | ≈ 0% |
| Load point deflection | 1.121 in | 1.186 in | +5.8% |
 
**Maximum normal stress:** The FEM maximum normal stress is 97.5 ksi in tension and −88.3 ksi in compression, at the sharp corners where the drive meets the handle. Just like the baseline, this is a stress concentration that beam theory doesn't capture. Since the corner is perfectly sharp, it is also a singularity, so the peak depends on the mesh. My final model used a finer mesh than the baseline, which is part of why the peak is higher here. Away from the corner, the FEM matches the hand calculation well: about 0.5 in from the drive center, the FEM gives 43.3 ksi, which matches $$\sigma = \frac{6P(L-x)}{bh^2} \approx 43.3$$ ksi. Moving along the handle, the stress decreases (43.3 → 42.8 → 42.3 → 41.7 → 41.2 ksi) as the bending moment decreases. In a real wrench, a fillet at the drive-handle junction would bring the peak down to a finite value, and adding one would be the next design iteration.
 
**Load point deflection:** The FEM load point deflection is 1.186 in, about 6% higher than the hand calculation of 1.121 in, and it meets the 1 in requirement. Like the baseline, the FEM is higher because only the upper 0.4 in of the drive is fixed, so the drive and the material around it deform a little and let the root of the handle rotate.
 
**Sensitivity:** The sensitivity of my wrench is 1.186 in / 600 in-lbf ≈ **1.98 × 10⁻³ in per in-lbf**, compared with 0.465 in / 600 in-lbf ≈ 7.75 × 10⁻⁴ in per in-lbf for the baseline. That makes my design about 2.5 times more sensitive, so it's easier to read.

## Weight, Cost and Environmental Factors

My final design weighs 1.19 lb, about 15% more than the 1.04 lb baseline because of the longer 22 in handle, but still light enough to handle comfortably. At $3.17/lb, the material cost is about $3.77, lower than the $6.26 of the M42 baseline. 15-5PH is recyclable, so the wrench can be reclaimed as stainless scrap at the end of its life. Its resistance to fresh-water corrosion is rated excellent, so the tool needs no plating or coating to resist rust in a shop environment. Its machinability is rated average, comparable to the baseline M42, so it can be produced with standard machining processes without the tooling cost and slow cutting speeds of a material like titanium.

| Factor | Value |
|---|---|
| Weight | 1.19 lb |
| Material cost | $3.77 |
| Recyclable | Yes |
| Fresh water corrosion resistance | Excellent |
| Machinability | Average |

---

# Reflection

<details markdown="1">
<summary><strong>1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?</strong></summary>
 
If I were actually going to sell this wrench, I'd think about a lot more than stress and deflection. For safety, I'd add a fillet where the drive meets the handle, since my FEM showed that's where the stress peaks, and I'd make sure the scale is easy to read so people don't over-tighten bolts. I'd also want the wrench to wear out in a noticeable way before it becomes unsafe. Economically, I'd look at the full manufacturing cost, including machining time, heat treatment, calibration for every wrench, and how the price compares to other torque wrenches. Environmentally, 15-5PH is recyclable, but I'd also consider the energy used in making and heat treating stainless steel, and I'd want the wrench to last a long time so it doesn't get thrown away. For aesthetics and ergonomics, I'd add a comfortable grip, make the wrench feel balanced, and give it a clean finish.
 
</details>
 
<details markdown="1">
<summary><strong>2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?</strong></summary>
 
Right now my design is basically a bar with a drive on it, so there's a lot I'd need to learn to make it a real product. I'd need to understand torque tool standards like ASME B107 and ISO 6789, and how torque wrenches are calibrated and tested for accuracy. I'd also need to learn more about manufacturing: how the handle and drive would actually be machined and heat treated, GD&T and tolerancing, and how to estimate the full production cost, not just the raw material price. Finally, I'd want experience with physical prototyping and fatigue testing to check that the wrench lasts as long as my calculations say it will.
 
</details>
 
<details markdown="1">
<summary><strong>3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?</strong></summary>
 
I would start with primary sources like the published standards for torque tools, engineering handbooks, and material datasheets from suppliers. I would also talk to people with hands-on experience, like machinists, manufacturing engineers, and senior engineers, since they know what's actually easy or hard to make. Supplier application engineers would be helpful for questions about specific materials or heat treatments. I'd also buy and take apart existing torque wrenches to see how they're built, and build and test my own prototypes, since testing catches things that analysis misses.
 
</details>
 
<details markdown="1">
<summary><strong>4. Why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?</strong></summary>
 
This project showed me that a design that passes every hand calculation can still have problems you don't expect, like the stress concentration at the drive that only showed up in the FEM. Materials, software, and standards keep changing, and every new project brings something I haven't seen before, so I can't rely only on what I learned in class. I plan to keep learning by working on hands-on projects through project teams and personal projects, asking questions of more experienced engineers, and keeping up with new tools and standards in my field.
 
</details>

---

# MATLAB Code

<details markdown="1">
<summary><strong>Click to view my MATLAB design script</strong></summary>

```matlab
% MAE 3270 Final HW, Hand Calc Script
name = '15-5PH Stainless Steel, H1025';  % material name
M = 600;                                % max torque (in-lbf)
L = 22;                                 % length from drive to where load applied (inches)
h = 0.425;                              % width
b = 0.45;                               % thickness
E = 30.E6;                              % Young's modulus (psi), high end 
nu = 0.275;                             % Poisson's ratio
su = 143.E3;                            % yield strength, ductile material (psi), low end
KIC = 90.2E3;                           % fracture toughness (psi sqrt(in)), low end
sfatigue = 73.E3;                       % fatigue strength est from graph
rho = 0.283;                            % pound per cubic inch, avg
cost = 3.17;                            % dollars per pound, avg
recyclable = 'yes';                     % from database
fresh_water_resistance = 'excellent';   % from database
machinability = 'average';              % from database

a = 0.04;                               % assumed crack depth (inches)
F = 1.12;                               % edge crack geometry factor

% Calculations
P = M/L;                                % lateral load at handle (lbf)
I = b*h^3/12;                           % area moment of inertia (in^4)
c = h/2;                                % distance to outer fiber (in)

sigma_max = M*c/I;                      % max normal stress (psi)
delta = P*L^3/(3*E*I);                  % load point deflection (in)

KI = F*sigma_max*sqrt(pi*a);            % stress intensity factor (psi sqrt(in))

X_o = su/sigma_max;                     % safety factor for strength
X_K = KIC/KI;                           % safety factor for crack growth
X_S = sfatigue/sigma_max;               % safety factor for fatigue

weight = rho*b*h*L;                     % lb
material_cost = weight*cost;            % dollars

% Outputs
fail = ' (fails this criterion)';

fprintf('%s\n\n', name);

fprintf('Stress and deflection analysis\n');
if delta < 1
    fprintf('load point deflection = %.3f in%s\n', delta, fail);
else
    fprintf('load point deflection = %.3f in\n', delta);
end
fprintf('max normal stress = %.2f ksi\n\n', sigma_max/1e3);

fprintf('Safety factor results\n');
if X_o < 2
    fprintf('safety factor for strength = %.2f%s\n', X_o, fail);
else
    fprintf('safety factor for strength = %.2f\n', X_o);
end
if X_K < 2
    fprintf('safety factor for crack growth = %.2f%s\n', X_K, fail);
else
    fprintf('safety factor for crack growth = %.2f\n', X_K);
end
if X_S < 1.5
    fprintf('safety factor for fatigue = %.2f%s\n\n', X_S, fail);
else
    fprintf('safety factor for fatigue = %.2f\n\n', X_S);
end

fprintf('Environmental and economic factors\n');
fprintf('weight = %.2f lb\n', weight);
fprintf('material cost = %.2f\n', material_cost);
fprintf('Recyclable, %s\n', recyclable);
fprintf('Resistance to fresh water corrosion, %s\n', fresh_water_resistance);
fprintf('machinability rating, %s\n', machinability);

% Requirements check
% deflection >= 1 in, X_o >= 2 (strength), X_K >= 2 (crack growth), X_S >= 1.5 (fatigue)
if delta >= 1 && X_o >= 2 && X_K >= 2 && X_S >= 1.5
    fprintf('\nSUCCESS: design meets all requirements\n');
else
    fprintf('\nFAIL: design does not meet all requirements\n');
end
```

</details>
