# Design and Simulation of Ring Resonator for Gas Detection using Lumerical FDTD

## Overview

This project presents the design and simulation of a silicon photonic **microring resonator** for gas sensing applications using **Ansys Lumerical FDTD**. The sensor operates by detecting changes in the surrounding refractive index through resonance wavelength shifts in the transmission spectrum. Performance parameters including resonance wavelength, Free Spectral Range (FSR), Quality Factor (Q-factor), effective refractive index, and sensitivity were analyzed to evaluate the sensing performance of the device.

---

## Research Objectives

- Design a silicon microring resonator for optical gas sensing.
- Simulate light propagation using Lumerical FDTD.
- Analyze the transmission spectrum.
- Determine resonance wavelength.
- Calculate Free Spectral Range (FSR).
- Calculate Quality Factor (Q-factor).
- Estimate sensor sensitivity.
- Study resonance wavelength shift due to gas.

---

# Device Structure

The figure below illustrates the silicon microring resonator coupled with a straight bus waveguide through evanescent coupling.

*(Insert Device Structure Image)*

---

# Working Principle

Light is launched into the bus waveguide using an optical mode source. A portion of the optical field couples into the ring resonator through evanescent coupling. At resonance wavelengths, constructive interference occurs inside the ring, resulting in sharp transmission dips. When the surrounding refractive index changes due to gas exposure, the resonance wavelength shifts. This wavelength shift is used to detect the presence of gas.

---

# Simulation Methodology

The device was simulated using **Ansys Lumerical FDTD**.

Simulation steps:

1. Designed the straight silicon waveguide.
2. Designed the circular microring resonator.
3. Coupled the waveguide and ring using evanescent coupling.
4. Added an optical mode source.
5. Placed transmission monitors.
6. Configured the wavelength sweep around **1550 nm**.
7. Executed the FDTD simulation.
8. Extracted the transmission spectrum.
9. Calculated FSR, Q-factor and sensitivity.

---

# Electric Field Distribution

The electric field distribution demonstrates optical confinement inside the microring resonator at resonance.

*(Insert Electric Field Distribution Image)*

---

# Transmission Spectrum

The transmission spectrum exhibits resonance dips corresponding to the optical resonance condition of the microring resonator.

*(Insert Transmission Spectrum Image)*

---

# Resonance Shift for Gas Detection

The resonance wavelength shifts when the surrounding refractive index changes from air to gas. This wavelength shift forms the basis of optical gas sensing.

*(Insert Resonance Shift Image)*

---

# Simulation Results

| Parameter | Value |
|-----------|-------|
| Technology | Silicon Photonics |
| Simulation Tool | Ansys Lumerical FDTD |
| Effective Radius | 20 μm |
| Resonance Wavelength | 1521.95 nm |
| Resonance Shift | 20.05 nm |
| Refractive Index Change | 0.0015 |
| Sensitivity | 13366.7 nm/RIU |
| Free Spectral Range (FSR) | 48.52 nm |
| Quality Factor (Q-factor) | **Update after final verification** |

---

# Key Features

- Silicon Photonic Microring Resonator
- Optical Gas Sensor
- Evanescent Coupling
- Resonance Wavelength Analysis
- Free Spectral Range (FSR)
- Quality Factor (Q-factor)
- Sensitivity Estimation
- Electric Field Analysis
- Lumerical FDTD Simulation

---

# Tools Used

- Ansys Lumerical FDTD
- Silicon Photonics
- Optical Mode Source
- Power Monitor
- MATLAB (Post-processing)

---

# Applications

- Optical Gas Sensors
- Biosensors
- Refractive Index Sensors
- Integrated Photonics
- Lab-on-Chip Systems
- Environmental Monitoring

---

# Future Scope

- Improve sensitivity using slot waveguides.
- Increase Q-factor through optimized coupling.
- Extend the design for biosensing applications.
- Integrate the sensor with silicon photonic integrated circuits.

---

# References

1. B. E. Little et al., "Microring Resonator Channel Dropping Filters", Journal of Lightwave Technology, 1997.

2. Govind P. Agrawal, Fiber-Optic Communication Systems, Wiley.

3. Lumerical FDTD Solutions User Guide.

4. Silicon Photonics Design – Cambridge University Press.

---

# Author

**Abhishek Pratap Rana**

M.Tech (Research), Electronics and Communication Engineering

Indian Institute of Technology (ISM) Dhanbad
