<!-- PROJECT HEADER -->
<h1 align="center">Open Australian EEC (IV & V) Project</h1>

<p align="center">
  Reverse engineering, definitions, and tuning resources for Australian Ford EEC ECUs
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-blue">
  <img src="https://img.shields.io/badge/Release-Upcoming_v1.3-orange">
  <img src="https://img.shields.io/badge/Copyright License-GPL--3-green">
</p>

---

## 🚗 Overview

Welcome to the **Open Australian EEC Project**.

This repository aims to make publicly available the **best current definitions, reverse engineering insights, and tooling** for Australian Ford Electronic Engine Control systems.

These ECUs are found in vehicles such as:
- EA → AU Falcons
- X-series Falcons
- Potentially Ford (Australia) platforms of the era


## ⚠️ Important Notice

> **CHECK THE ISSUES TAB FIRST**

Before using any definitions or binaries:

- Check the **Issues tab** for known problems  
- Be aware these files are **work-in-progress**  
- Use at your own risk - Read through this page before downloading


## 📡Download

Use the **Code** button above to **Download ZIP**


## 🚀 Release Version 1.3 - The Advanced Calibration Update

> A major release focusing on advanced settings, fixes to various long running bugs, new patches and documentation improvements

### 🚗 Planned Support Status  
<p align="left">  
<img src="https://img.shields.io/badge/NGIC9-Released-green">
<img src="https://img.shields.io/badge/NGVB5-Supported-blue"><br>
<img src="https://img.shields.io/badge/HWAD3-Supported-blue">
<img src="https://img.shields.io/badge/NVMG84-Supported-blue"><br>
<img src="https://img.shields.io/badge/N4ABG-Supported-blue">
<img src="https://img.shields.io/badge/NVAF9-Supported-blue"><br><br>
<img src="https://img.shields.io/badge/3DAC-Discontunued-orange"><br>
<img src="https://img.shields.io/badge/N9XJ4-Discontunued-orange"><br>
</p>

### ✨ Feature Set

- [ ] Full Time Wideband Closed Loop Patch (*With Supported Wideband Controller*)
- [ ] Advanced Engine Speed Limiting Patch for Fuel or Spark Hard or Mild Cuts
- [ ] Other Small Quality of Life Patches, Definition Catagories Restructured
- [ ] Full BTR Control. Line Pressure Calculation, Shift Points, S6 Activation, etc
- [ ] More Fueling Settings Added, Closed Loop Activation, Deactivation, Decel Fuel Cutoff Controls, Lean Cruise Controls and Others
- [ ] Diagnostic Settings Added, Edit obd live data config, configure faults, etc
- [ ] Initial addition of NGICX settings, intended for the future release of NGICX
- [ ] Many other minor changes and addition


## 📂 Repository Structure

To get only the files for your car, look for the folder matching your vehicle type. Inside are definitions and base / example tunes if available.


## 🧠 Features & Capabilities

This project provides access to:

- 🔧 Advanced ECU definition files (XDF)
- 🛠 Base tunes and calibration examples to help you setup advanced features

Also available directly via Midnight Tuning:
- 💻 ADX Files for Realtime Data Feedback on Moates Quarterhorse Chips
- 📜 Calibration Guides with tips and tricks for Advanced Tuners and Calibrators
- 📧 Ready Made Complete Tunes for Basic Setups


## 🛠 Tools & Requirements

To use this repository effectively:

- **TunerPro** - Or any other tool fully supporting the .xdf format

To actually tune a vehicle:
- **Ti Performance J3 Chip** -- Recommended for Most
- **Moates QuarterHorse (QH)** -- For Live Tuning Support

For EEC-V tuning only:
- **Any ECU Flashing Tool supporting .bin** -- Bin Size Conversion Likely Required


## 🤝 Contributing

Contributions are welcome!

If you:
- Find definition or patch issues 
- Have definition improvements of your own to submit  
- Or have anything else to add

➡️ Open an issue or submit a pull request

☎️ Contact Midnight Tuning Directly - [Here](https://www.midnightuning.shop/)

## 🤝 Recognized Contributors 
A big thank you to these people, for contributions to this project:

-Jason Bolger (And Ti Performance)

-Steven Bruzzz (Contributor of 3BDC's current version)


## ⚠️ Emissions & Legal Compliance

Some files and modifications provided in this repository may:

- Alter or disable factory emissions control systems  
- Cause a vehicle to become **non-compliant with local laws and regulations**  

It is **solely the responsibility of the user** to:

- Ensure compliance with all applicable **local, state, and national laws**
- Verify that any modifications are legal for their intended use
- Restrict use to **off-road or motorsport applications** where required

The repository maintainers and contributors **accept no responsibility** for:

- Illegal use of these materials  
- Circumvention of emissions regulations  
- Use on public roads where such modifications are prohibited  

By downloading or using any content from this repository, you agree to these terms.


## ⭐ Support the Project

If you find this useful:
- Star the repo ⭐
- If you feel it is warranted, send me a coffee!
- Submit an issue request for any problems or potential improvements
