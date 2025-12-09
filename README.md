PRESSURE-VESSEL-FATIGUE-ANALYZER-v4.0 Draft

Mechanical Fatigue PRO - Advanced Fatigue Analysis Software
🌟 Overview
Mechanical Fatigue PRO is a professional-grade desktop application for fatigue analysis of mechanical components, designed specifically for engineers working with pressure vessels, pipelines, and structural components. The software implements Miner's cumulative damage rule with advanced features for comprehensive fatigue life assessment.

https://img.shields.io/badge/Version-3.1-blue
https://img.shields.io/badge/Python-3.8%252B-green
https://img.shields.io/badge/License-MIT-orange

✨ Key Features
🔧 Advanced Engineering Analysis
Multiple S-N Curve Standards: Support for Default, ASME, and EN standards

Comprehensive Material Library: Predefined materials from ASME, EN, and API standards

Custom Material Support: Ability to define custom materials with user-specified UTS

Goodman Correction: Mean stress correction for enhanced accuracy

Stress Concentration Factors: Consideration of Kt and Kw factors

📊 Visualization & Reporting
Interactive Plots: S-N curves, damage per block, cumulative damage visualization

Zoom & Scroll Support: Enhanced plot interaction with mouse scroll and keyboard shortcuts

Professional HTML Reports: Bilingual reports (English/Persian) with MathJax support

Step-by-Step Calculations: Detailed calculation breakdown in reports

Export Capabilities: Export results to HTML (printable to PDF via browser)

🌐 International Support
Bilingual Interface: Full English and Persian (فارسی) language support

RTL Support: Complete right-to-left layout for Persian language

Culturally Adapted: Persian calendar, fonts, and formatting in reports

💻 User Experience
Modern UI: Built with ttkbootstrap for professional appearance

Dark/Light Themes: Switch between themes for comfortable viewing

Tooltip Guidance: Comprehensive help text for all input fields

Project Management: Save/load project files in JSON format

Keyboard Shortcuts: Quick navigation and plot control

📋 Technical Specifications
Supported Materials
The software includes an extensive material library with standards from:

ASME Standards: ASTM A516, A36, SA-387, SA-285

European Standards: EN 10028-2 series (P355GH, P295GH, P460NH)

API Standards: API 5L X52, X60, X70

Custom Materials: User-defined materials with custom UTS values

Stress Analysis Methods
Hoop Stress Calculation: σ_h = (ΔP × R) / t

Longitudinal Stress Calculation: σ_L = (ΔP × R) / (2t)

Von Mises Equivalent Stress: σ_vm = √(σ_h² + σ_L² - σ_h·σ_L)

Goodman Mean Stress Correction: σ_eff = σ' / [1 - (σ_mean/UTS)]

Miner's Cumulative Damage Rule: D = Σ(n_i / N_i)
