# Design and Simulation of Ring Resonator for Gas Detection using Ansys Lumerical FDTD

![Platform](https://img.shields.io/badge/Simulation-Ansys%20Lumerical%20FDTD-blue)
![Domain](https://img.shields.io/badge/Domain-Silicon%20Photonics-green)
![Application](https://img.shields.io/badge/Application-Optical%20Gas%20Sensor-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📖 Overview

This project presents the **design and simulation of a silicon microring resonator for optical gas sensing** using **Ansys Lumerical FDTD**.

The sensor detects variations in the surrounding refractive index by monitoring resonance wavelength shifts in the transmission spectrum. Performance metrics such as **Resonance Wavelength**, **Free Spectral Range (FSR)**, **Quality Factor (Q-factor)** and **Sensitivity** were analyzed to evaluate the sensing performance.

---

# Table of Contents

- Overview
- Research Objectives
- Device Structure
- Working Principle
- Simulation Methodology
- Electric Field Distribution
- Transmission Spectrum (Before Gas Detection)
- Transmission Spectrum (After Gas Detection)
- Simulation Results
- Applications
- Tools Used
- Future Scope
- References

---

# Research Objectives

- Design a silicon microring resonator.
- Simulate optical propagation using Ansys Lumerical FDTD.
- Obtain the transmission spectrum.
- Determine resonance wavelength.
- Calculate Free Spectral Range (FSR).
- Calculate Quality Factor (Q-factor).
- Estimate sensor sensitivity.
- Analyze resonance wavelength shift for gas detection.

---

# Device Structure

The sensor consists of a straight silicon bus waveguide coupled to a circular microring resonator through evanescent coupling. Light propagating through the bus waveguide couples into the ring at resonance wavelengths, producing distinct transmission dips.

<p align="center">
<img src="device_structure.png" width="700">
</p>

---

# Working Principle

A broadband optical source launches light into the bus waveguide.

At resonance wavelengths,

- Light couples into the microring.
- Constructive interference builds inside the ring.
- Output transmission decreases.
- Resonance appears as a dip in the transmission spectrum.

When the surrounding refractive index changes due to gas exposure, the resonance wavelength shifts. This wavelength shift is measured to detect gas concentration.

---

# Simulation Methodology

The device was designed and simulated using **Ansys Lumerical FDTD**.

Simulation workflow:

1. Designed silicon bus waveguide.
2. Designed circular microring resonator.
3. Created evanescent coupling region.
4. Added optical mode source.
5. Placed power monitors.
6. Configured wavelength sweep around 1550 nm.
7. Performed FDTD simulation.
8. Extracted transmission spectrum.
9. Calculated sensing parameters.

---

# Electric Field Distribution

The electric field distribution illustrates strong optical confinement inside the resonator cavity at resonance. Efficient field confinement enhances the interaction between light and the surrounding medium, improving sensing performance.

<p align="center">
<img src="electric_field.png" width="700">
</p>

---

# Transmission Spectrum (Before Gas Detection)

The figure below shows the transmission spectrum before introducing the target gas. The resonance dips represent wavelengths where constructive interference occurs inside the resonator.

<p align="center">
<img src="Transmission Spectrum.png" width="700">
</p>

---

# Transmission Spectrum (After Gas Detection)

After introducing the target gas, the surrounding refractive index changes, causing the resonance wavelength to shift. This resonance shift forms the basis of optical gas sensing.

<p align="center">
<img src="Transmission spectrum After Gas Detection.png" width="700">
</p>

---

# Simulation Results

| Parameter | Value |
|------------|------------|
| Simulation Tool | Ansys Lumerical FDTD |
| Technology | Silicon Photonics |
| Ring Radius | 20 μm *(Update if different)* |
| Operating Wavelength | 1550 nm |
| Resonance Wavelength | 1521.95 nm *(Update if required)* |
| Resonance Shift | 20.05 nm *(Update if required)* |
| Refractive Index Change | 0.0015 *(Update if required)* |
| Free Spectral Range (FSR) | 48.52 nm *(Verify)* |
| Quality Factor (Q-factor) | *(Update after verification)* |
| Sensitivity | 13366.7 nm/RIU *(Verify)* |

---

# Key Features

- Silicon Microring Resonator
- Optical Gas Sensor
- Evanescent Coupling
- Resonance Wavelength Analysis
- Free Spectral Range (FSR)
- Quality Factor (Q-factor)
- Sensitivity Estimation
- Electric Field Analysis
- Ansys Lumerical FDTD Simulation

---

# Applications

- Optical Gas Sensors
- Biosensors
- Refractive Index Sensors
- Silicon Photonic Integrated Circuits
- Environmental Monitoring
- Biomedical Diagnostics
- Lab-on-Chip Devices

---

# Tools Used

- Ansys Lumerical FDTD
- Silicon Photonics
- Optical Mode Source
- Power Monitor
- MATLAB (Post Processing)

---

# Future Scope

- Improve Q-factor using optimized coupling.
- Increase sensitivity using slot waveguides.
- Extend the sensor for biosensing applications.
- Integrate with photonic integrated circuits (PICs).
- Develop compact on-chip optical sensing systems.

---

# References

1. B. E. Little et al., *Microring Resonator Channel Dropping Filters*, Journal of Lightwave Technology.

2. Govind P. Agrawal, *Fiber-Optic Communication Systems*, Wiley.

3. Ansys Lumerical FDTD Solutions Documentation.

4. Silicon Photonics Design, Cambridge University Press.

---

# Author

**Abhishek Pratap Rana**

M.Tech (Research), Electronics and Communication Engineering

Indian Institute of Technology (ISM) Dhanbad

GitHub: https://github.com/YOUR_USERNAME
