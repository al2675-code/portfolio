---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/vapor-compression-refrigeration-cycle.png
imagealt: The system is a conventional vapor-compression refrigeration cycle consisting of a compressor,condenser, expansion valve, and evaporator.
---
An automobile air-conditioning system is to be redesigned to use R-1234yf instead of R-134a.
The redesigned system must provide the same evaporator cooling capacity while operating at
the same evaporator temperature.

![Reference Table]({{ "assets/images/requirements.png" | relative_url }}){: .inline-image-l"}

First, a complete R-134a baseline is specified.

![Reference Table]({{ "assets/images/R-134a.png" | relative_url }}){: .inline-image-l"}

I used R-1234yf property tables to determine the operating conditions and
performance of the replacement system. The purpose is to determine what changes when the refrigerant is changed, even though the required cooling service remains the same.

## R-1234yf Operating pressures
Evaporator: P₁ = P₄ = P_sat(5 °C) = 3.73 bar  

Condenser: P₂ = P₃ = P_sat(50 °C) = 13.02 bar  

Pressure ratio: r_p,yf = 13.02 / 3.73 = 3.49  

(r_p,134a- r_p,yf)100 / r_p,yf = (3.64-3.49)100 / 3.49 = -4.1%  

Pressure ratio for R-1234yf is  about 4.1% lower than for R-134a.  

## R-1234yf State table
![State Table]({{ "assets/images/R-1234yf-state-table.png" | relative_url }}){: .inline-image-l"}

State 4: h₄ = h₃ = 269.85 kJ/kg  

 x₄ = (h₄- h_f) / h_fg = (269.85 kJ/kg − 206.51 kJ/kg) / 160.01kJ/kg = 0.396  

State 2s: s_2s= s₁ = 1.5987 kJ/kg·K , s_g (50 °C) = 1.6092 kJ/kg·K  

Since s₁ < s_g , the isentropic end state is inside the saturation dome.  

x_2s = (s_2s- s_f) / s_fg = (1.5987 kJ/kg·K − 1.2312 kJ/kg·K) / 0.3780 kJ/kg·K = 0.972  

h_2s = h_f - x_2s(h_fg) = 269.85 kJ/kg + 0.972(122.13 kJ/kg) = 388.59 kJ/kg  

State 2. h₂ = h₁ + (h_2s -h₁) / η_c = 366.52 kJ/kg + (388.59 kJ/kg − 366.52 kJ/kg) / 0.75 = 395.95 kJ/kg  

## R-1234yf Performance
qe = h₁ − h₄ = 366.52 kJ/kg − 269.85 kJ/kg= 96.67 kJ/kg  

ṁ = 6.50 kW / 96.67 kJ/kg= 0.06724 kg/s  

Ẇc = 0.06724 kg/s (29.42 kJ/kg) = 1.978 kW  

COP_R = 6.50 kW / 1.978 kW = 3.29  

Q̇c = 6.50kW + 1.978 kW = 8.48 kW  

V̇₁ = 0.06724 kg/s (0.0482 m³/kg) = 0.00324 m³/s = 11.67 m³/h  

## Performance Comparison
![Comparision Table]({{ "assets/images/performance-comparison.png" | relative_url }}){: .inline-image-l"}
## Evaluation
1. Mass flow rate increased by 33.6%
2. Volume flow rate increased by 14.6%
3. Displacement: V_d,yf / V_d,134a = 11.68 / 10.19 = 1.146, or a 14.6% increase needed.
4. Compressor power increased by 10.5%
5. COP decreased by 9.5%
6. Heat rejection increased by 2.3%
7. The evaporator pressure rises by 0.105 bar (+2.9%) and the condenser pressure falls by 0.166 bar (−1.3%). The pressure ratio decreased by 4.1%.  

Conclusion: Changing the compressor and expansion valve may be necessary, because the differences in refrigerants alone changes the mass flow rate and inlet volume flow. The compressor needs to take about 14.6% more volume at the same speed and volumetric efficiency. The compressor size can be increased. The expansion valve passes about 33.6% more mass, so we can increase the size of the orifice.
