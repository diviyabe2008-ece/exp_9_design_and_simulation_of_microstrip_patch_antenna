# Exp_9_design_and_simulation_of_microstrip_patch_antenna
Design and Simulation of a Microstrip Patch Antenna using using Ansys HFSS

# Experiment 9 — Design and Simulation of a Microstrip Patch Antenna Using Ansys HFSS

---

## Aim

To design and simulate a rectangular microstrip patch antenna at a specified resonant frequency using Ansys HFSS, and to study its return loss, VSWR, bandwidth, gain and radiation pattern.

## Software Used

Ansys HFSS (High Frequency Structure Simulator)

---

## Theory

A **microstrip patch antenna** consists of a thin metallic patch on one side of a dielectric substrate, with a ground plane on the other side. It is low profile, lightweight, easy to fabricate and integrate with microwave circuits, making it popular in wireless communication, radar and satellite applications. Its main drawbacks are narrow bandwidth and low gain compared to other antenna types.

### Design Equations

For a rectangular patch operating in the dominant TM₀₁₀ mode, the standard transmission-line model gives:

**1. Width of the patch:**

```
W = (c / 2f_r) × √(2 / (ε_r + 1))
```

**2. Effective dielectric constant:**

```
ε_reff = (ε_r + 1)/2 + (ε_r − 1)/2 × [1 + 12h/W]^(−1/2)
```

**3. Length extension (fringing effect):**

```
ΔL = 0.412h × [(ε_reff + 0.3)(W/h + 0.264)] / [(ε_reff − 0.258)(W/h + 0.8)]
```

**4. Actual length of the patch:**

```
L = c / (2 f_r √ε_reff) − 2ΔL
```

**5. Ground plane dimensions** (typically extended by 6h on each side):

```
L_g = L + 6h
W_g = W + 6h
```

where:

* c = velocity of light
* f_r = resonant (design) frequency
* ε_r = dielectric constant of the substrate
* h = height (thickness) of the substrate

### Feeding Techniques

The patch can be excited using several methods, most commonly:

* **Microstrip line feed** — an edge feed with an inset cut into the patch to match the 50 Ω line impedance.
* **Coaxial (probe) feed** — the inner conductor of a coaxial connector is soldered directly to the patch at a point where the input impedance is 50 Ω.

This experiment uses the **inset microstrip line feed** (or coaxial probe feed, as specified) for excitation.

---

## Design Specifications

| Parameter | Value |
|---|---|
| Resonant frequency, (f_r) | 2.4 GHz |
| Dielectric constant, (ε_r) |4.4 |
| Substrate height (h)| 1.6 mm |
| Wavelength (λ) | 125 mm |
| Patch width (W) | 38.04 mm |
| Patch length (L) | 29.44 mm |
| Ground plane Length (L_g) | 39.04 mm |
| Ground plane Width (W_g) | 47.64 mm |
| Feed type | Microstrip inset feed  |
| Feed line width (50 Ω) | 3.0 mm |
| Feed point / inset depth | 10.83 mm |


## Procedure

1. **Launch Ansys HFSS** and create a new project. Insert an **HFSS Design** with solution type **Driven Terminal** or **Driven Modal**.
2. **Set the model units** to mm.
3. **Draw the substrate:**
   - Create a rectangular box of dimensions L_g × W_g × h and assign the dielectric material (e.g., FR-4, Rogers RT/Duroid) with the required ε_r.
4. **Draw the ground plane:**
   - Create a rectangular sheet of L_g × W_g on the bottom face of the substrate and assign it as a **Perfect E (PEC)** boundary.
5. **Draw the patch:**
   - Create a rectangular sheet of L × W on the top face of the substrate and assign it as **Perfect E (PEC)**.
6. **Design the feed line:**
   - For a microstrip feed, draw a 50 Ω feed line of the calculated width connecting to the patch (with an inset notch if using inset feed), and excite it with a **Lumped Port** at the outer edge.
   - For a coaxial feed, create a via/probe from the ground plane to the patch at the 50 Ω impedance point and excite it with a **Lumped Port** or **Wave Port** at the coaxial cross-section.
7. **Create the air box and radiation boundary:**
   - Draw an air box around the entire structure, at least λ/4 away from the patch on all sides (and above it).
   - Assign the outer faces of the air box as a **Radiation Boundary**.
8. **Set up the analysis:**
   - Add a **Solution Setup** with the solution frequency equal to f_r.
   - Add a **Frequency Sweep** (Interpolating/Fast) covering the band of interest.
9. **Add far-field reports:**
   - Insert a **Far Field Setup** (Infinite Sphere) for the 2-D and 3-D radiation patterns.
10. **Validate and run the simulation** (Validation Check → Analyze All).
11. **Post-process the results:**
    - Plot **S11 (return loss)** vs frequency and note the resonant frequency and −10 dB bandwidth.
    - Plot **VSWR** vs frequency.
    - Plot the **2-D E-plane and H-plane** radiation patterns and the **3-D gain pattern**.
    - Note the **gain**, **directivity** and **radiation efficiency** at resonance.

---

## Observations

<img width="405" height="418" alt="image" src="https://github.com/user-attachments/assets/1310141f-66e4-42b0-a8fc-c03963d724c0" />

<img width="405" height="418" alt="image" src="https://github.com/user-attachments/assets/10911dd4-696c-421d-a8e1-b553b5b4fe29" />


## Simulation Results
| Parameter | Value |
|---|---|
| Resonant frequency  | 2.4 GHz |
| Return Loss (S11) | -25 dB |
| VSWR | 1.12 |
| Gain | 6.5 dBi |


### GRAPHS


##  S11 vs frequency
<img width="427" height="285" alt="image" src="https://github.com/user-attachments/assets/f768e6bd-ba28-42a1-83f0-e40399c94ac9" />

<img width="427" height="285" alt="image" src="https://github.com/user-attachments/assets/d4909316-e2f5-44a8-9040-366807ff9662" />


##  VSWR vs frequency
<img width="427" height="285" alt="image" src="https://github.com/user-attachments/assets/42f8b71a-c444-48c6-b9a2-965e5e9782b9" />

<img width="472" height="285" alt="image" src="https://github.com/user-attachments/assets/6087875e-5772-4005-8418-96ac07c72f8c" />

## 2-D E-plane and H-plane radiation patterns
<img width="472" height="285" alt="image" src="https://github.com/user-attachments/assets/e3fdfa4d-6817-4935-9201-f58f4ee8d0d2" />


<img width="472" height="285" alt="image" src="https://github.com/user-attachments/assets/9f015f1e-65cf-4e39-ab63-b6efb006b3ba" />



---

## Precautions

1. Ensure the air box / radiation boundary is at least λ/4 away from the patch structure on all sides.
2. Use a fine mesh near the feed point and patch edges for accurate convergence.
3. Verify the substrate material properties (ε_r, loss tangent, thickness) before running the simulation.
4. Check the port impedance and de-embedding settings before reading S11/VSWR values.
5. Validate the geometry (no overlapping or unassigned boundaries) before analysis.

## Result

Resonant Frequency = 2.4 GHz  

Return loss = -25 dB

VSWR = 1.12

Gain = 6.5 dBi


## Conclusion

A rectangular microstrip patch antenna was designed and simulated at 2.4 GHz using Ansys HFSS.

