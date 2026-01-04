---
marp: true
theme: gaia
_class: lead
paginate: true
backgroundColor: #1a1a1a
color: #e0e0e0
style: |
  section { font-family: 'Inter', sans-serif;  font-size: 30px}
  h1 { color: #4db6ac; }
  h3 { color: #80cbc4; }
  img { border-radius: 12px; display: block; margin: 0 auto; max-height: 380px; }
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;  
  }
math: mathjax
---

# The Alchemy of Sand
### A Journey of Semiconductor Manufacturing
**S. M. A Kahar Auhon** | MME, BUET
*Bridging Theory and Fabrication*

---

## Overview
### The Lifecycle of a Chip

A brief overview on how all this happens:

1. **The Foundation:** Crystal growth and wafer slicing.
2. **The Patterning Loop:** The repeating cycle of Resist $\rightarrow$ Light $\rightarrow$ Etch.
3. **The Modification:** Changing electrical properties (Doping).
4. **The Interconnect:** Building the 3D metal interconnects.
5. **The Final Form:** Dicing, binning, and packaging.



---

## 01. The Foundation: Growing the Canvas
### Czochralski (CZ) Method

- **The Input:** 99.9999999% Pure silicon (9N).
- **The Process:** A single seed crystal is dipped into the molten Silicon.
- **The Result:** A perfect lattice, minimizing charge carrier scattering. 

![invert contrast:70% width:550px](res/cz-method.png)


---

### Slicing the Wafers

We turn the grown crystal into individual sheets of silicon that we can work with.

<div class="columns">
<div>

- **The Input:** Monocrystalline silicon, $300\ mm$ in diameter, $2\ m$ tall.
- **The Process:** A diamond wire is used to cut individual wafers out of the crystal.
- **The Result:** $775\ \mu m$ thick silicon wafers, ready to be worked on.

</div>
<div>

![invert contrast:70% width:600px](res/wafer-slicing.png)

</div>
</div>

---

## 02. The Patterning Loop

![invert contrast:70% ](res/etch-process.png)

---

### Phase 1: The Chemical Stencil (Photoresist)

Manufacturing is too precise for a "physical" mask. We use chemistry.

- **Spin Coating:** A polymer "honey" is spun into a uniform nano-layer.
- **Positive vs. Negative:** - **Positive:** Light breaks bonds (washed away).
    - **Negative:** Light creates bonds (stays behind).
- **The Trade-off:** Resolution vs. Sensitivity.



---

### Phase 2: The Exposure (EUV Lithography)

<div class="columns">
<div>

- **The Problem:** $193\ nm$ light is like trying to draw with a thick crayon.
- **The Solution:** Extreme Ultraviolet ($13.5\ nm$) — the "Fine Liner."
- **The System Constraint:** EUV is absorbed by air and glass. 
- **The Hardware:** We use **Bragg Mirrors** in a vacuum.

</div>
<div>

![invert contrast:70% width:600px](res/euv-lithography.png)

</div>
</div>

---

### Phase 3: Development & Etching

The loop closes here. We turn a "soft" polymer pattern into a "hard" silicon structure.

- **Developing:** Rinsing away the soluble resist.
- **Wet Etching:** Chemical bath. Isotropic (rounds the edges).
- **Dry/Plasma Etching:** Ion bombardment. Anisotropic (straight walls).
- **System Outcome:** The "Stencil" is removed, leaving only the carved Silicon.



---

## 03. Modifying the Electrical Properties
### Ion Implantation & Annealing

- **The Goal:** Intentionally creating **Point Defects** to allow current flow ($n$-type vs $p$-type).
- **The Tool:** A particle accelerator for atoms.
- **Lattice Damage:** The impact makes the crystal "amorphous" (chaotic).
- **System Recovery:** **Thermal Anneal**—vibrating the lattice back into a perfect grid.


---

## 04. Metal Interconnects
### Wiring the System Together

Once the transistors are built, we need to connect billions of them. 

- **The Material:** Modern chips use **Copper** for its high conductivity, replacing older Aluminum designs.
- **The Dual Damascene Process:** We don't "etch" copper (it's hard to do cleanly). Instead, we carve "trenches" into an insulator and fill them with metal.
- **Vias:** These are the "elevators" that connect different floors of the metal interconnect levels.

---

## 05. Assembly: The Final Scale-Up
### Dicing, Binning, and Packaging

- **Dicing:** Separating the "Die" from the wafer.
- **Binning:** Testing every chip. Silicon isn't perfect; some chips run faster than others.
- **Packaging:** Managing heat and connecting the microscopic chip to the macroscopic world.



---

## Summary: The Repeatable Loop

Manufacturing is the art of repeating the **Patterning Loop** dozens of times to build a 3D structure.

**Deposit $\rightarrow$ Expose $\rightarrow$ Etch $\rightarrow$ Repeat.**

---

# Thank You!
### Let's Talk Systems.

