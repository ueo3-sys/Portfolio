---
title: Automobile A/C Refrigerant Conversion (R-134a to R-1234yf)
description: Thermodynamic analysis of converting a car air-conditioning system from R-134a to R-1234yf at the same cooling capacity, and what that change means for the compressor and expansion valve.
technologies: [Thermodynamics, Vapor-Compression Cycle, Property Tables]
image: /assets/images/r1234yf-project.png
imagealt: Diagram of a vapor-compression refrigeration cycle with a compressor, condenser, expansion valve, and evaporator.
featured: true
---

## Overview

An automobile air-conditioning system is being redesigned to use R-1234yf in place of R-134a. The new system has to deliver the same evaporator cooling capacity at the same evaporator and condenser temperatures. Starting from a complete R-134a baseline, I used R-1234yf property tables to find the new operating conditions and performance, then compared the two systems to see what has to change when the refrigerant changes.

**Course:** MAE 2210

## System and Assumptions

The system is a standard vapor-compression cycle: compressor (1 → 2), condenser (2 → 3), expansion valve (3 → 4), and evaporator (4 → 1).

| Parameter | Value |
|---|---|
| Evaporator cooling capacity, Q̇ₑ | 6.50 kW |
| Evaporator saturation temperature, Tₑ | 5 °C |
| Condenser saturation temperature, T_c | 50 °C |
| Compressor inlet superheat | 0 K (saturated vapor) |
| Condenser outlet subcooling | 0 K (saturated liquid) |
| Compressor isentropic efficiency, η_c | 0.75 |
| Expansion valve | Isenthalpic, h₄ = h₃ |

Other assumptions: steady state, no pressure losses in the heat exchangers or lines, and negligible changes in kinetic and potential energy.

## R-1234yf Property Data

All R-1234yf values come from the supplied saturated-temperature table and superheated-vapor tables. 5 °C and 50 °C are listed directly in the saturated table, so no interpolation was needed for P₁, P₂, h₁, s₁, v₁, or h₃.

| T (°C) | P_sat (bar) | h_f (kJ/kg) | h_g (kJ/kg) | s_f (kJ/kg·K) | s_g (kJ/kg·K) | v_g (m³/kg) |
|---|---|---|---|---|---|---|
| 5 | 3.731 | 206.51 | 366.52 | 1.0234 | 1.5987 | 0.048235 |
| 50 | 13.023 | 269.85 | 391.98 | 1.2312 | 1.6092 | — |

## Part A: Operating Pressures

- Evaporator pressure: P₁ = P₄ = P_sat(5 °C) = **3.731 bar abs**
- Condenser pressure: P₂ = P₃ = P_sat(50 °C) = **13.023 bar abs**
- Pressure ratio: rₚ = P₂ / P₁ = 13.023 / 3.731 = **3.49**

Compared with R-134a (rₚ = 3.64): (3.49 − 3.64) / 3.64 × 100 = **−4.1%**

## Part B: Thermodynamic States

**State 1 (saturated vapor at 5 °C, compressor inlet)**

- h₁ = h_g(5 °C) = 366.52 kJ/kg
- s₁ = s_g(5 °C) = 1.5987 kJ/kg·K
- v₁ = v_g(5 °C) = 0.048235 m³/kg

**State 3 (saturated liquid at 50 °C, condenser outlet)**

- h₃ = h_f(50 °C) = 269.85 kJ/kg

**State 4 (expansion-valve outlet)**

- h₄ = h₃ = 269.85 kJ/kg
- x₄ = (h₄ − h_f) / (h_g − h_f) = (269.85 − 206.51) / (366.52 − 206.51) = 63.34 / 160.01 = **0.396**

**State 2s (isentropic compressor outlet)**

s₂ₛ = s₁ = 1.5987 kJ/kg·K at P₂ = 13.023 bar.

*Region check:* at 13.023 bar, s_f = 1.2312 and s_g = 1.6092. Because s_f < s₂ₛ < s_g, state 2s lies **inside the saturation dome**, not in the superheated region, so the saturated table is used:

- x₂ₛ = (s₂ₛ − s_f) / (s_g − s_f) = (1.5987 − 1.2312) / (1.6092 − 1.2312) = 0.3675 / 0.3780 = **0.972**
- h₂ₛ = h_f + x₂ₛ(h_g − h_f) = 269.85 + 0.972(391.98 − 269.85) = 269.85 + 118.74 = **388.59 kJ/kg**
- T₂ₛ = 50 °C

**State 2 (actual compressor outlet)**

- h₂ = h₁ + (h₂ₛ − h₁) / η_c = 366.52 + (388.59 − 366.52) / 0.75 = 366.52 + 29.43 = **395.95 kJ/kg**

*Region check:* h₂ = 395.95 > h_g(50 °C) = 391.98, so the actual outlet is slightly superheated.

*Temperature by interpolation (13 bar superheated table, since 13.023 bar ≈ 13 bar):* at 13 bar, h = 392.0 kJ/kg at 50 °C and 398.3 kJ/kg at 55 °C.

T₂ = 50 + 5 × (395.95 − 392.0) / (398.3 − 392.0) = 50 + 5 × (3.95 / 6.3) = **≈ 53 °C**

### R-1234yf State Table

| State | Description | P (bar abs) | T (°C) | Phase | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|---|---|---|---|---|---|---|---|
| 1 | Compressor inlet | 3.731 | 5 | Saturated vapor | 366.52 | 1.5987 | 0.048235 |
| 2s | Isentropic outlet | 13.023 | 50 | Wet mixture, x = 0.972 | 388.59 | 1.5987 | — |
| 2 | Actual compressor outlet | 13.023 | ≈ 53 | Slightly superheated | 395.95 | — | — |
| 3 | Condenser outlet | 13.023 | 50 | Saturated liquid | 269.85 | — | — |
| 4 | Expansion-valve outlet | 3.731 | 5 | Mixture, x = 0.396 | 269.85 | — | — |

## Part C: R-1234yf System Performance

1. **Refrigeration effect:** qₑ = h₁ − h₄ = 366.52 − 269.85 = **96.67 kJ/kg**
2. **Mass flow rate:** ṁ = Q̇ₑ / qₑ = 6.50 / 96.67 = **0.06724 kg/s**
3. **Compressor power:** h₂ − h₁ = 395.95 − 366.52 = 29.43 kJ/kg, so Ẇ_c = ṁ(h₂ − h₁) = (0.06724)(29.43) = **1.98 kW**
4. **Cooling COP:** COP_R = Q̇ₑ / Ẇ_c = 6.50 / 1.979 = **3.285**
5. **Condenser heat rejection:** Q̇_c = Q̇ₑ + Ẇ_c = 6.50 + 1.979 = **8.48 kW**
6. **Compressor inlet volume flow:** V̇₁ = ṁv₁ = (0.06724)(0.048235) = 0.003243 m³/s × 3600 s/h = **11.68 m³/h**

## Comparison: R-134a vs. R-1234yf

Percent change = (R-1234yf − R-134a) / R-134a × 100

| Quantity | R-134a | R-1234yf | Calculation | % Change |
|---|---|---|---|---|
| Evaporator pressure (bar abs) | 3.626 | 3.731 | (3.731 − 3.626) / 3.626 | +2.9% |
| Condenser pressure (bar abs) | 13.189 | 13.023 | (13.023 − 13.189) / 13.189 | −1.3% |
| Pressure ratio | 3.64 | 3.49 | (3.49 − 3.64) / 3.64 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | (96.67 − 129.20) / 129.20 | −25.2% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | (0.06724 − 0.05031) / 0.05031 | +33.7% |
| Compressor work per kg (kJ/kg) | 35.56 | 29.43 | (29.43 − 35.56) / 35.56 | −17.2% |
| Compressor power (kW) | 1.79 | 1.98 | (1.979 − 1.79) / 1.79 | +10.6% |
| Cooling COP | 3.63 | 3.285 | (3.285 − 3.63) / 3.63 | −9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | (8.479 − 8.29) / 8.29 | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | (11.68 − 10.19) / 10.19 | +14.6% |

R-134a compressor work per kg = 286.22 − 250.665 = 35.56 kJ/kg. Absolute discharge enthalpies (286.22 vs. 395.95 kJ/kg) are not compared because the two property tables use different enthalpy reference states; only enthalpy differences are comparable.

## Part D: Evaluating the Conversion

**1. Mass flow rate.** The required mass flow rate rises **33.7%** (0.05031 → 0.06724 kg/s). R-1234yf absorbs about 25% less heat per kilogram (96.67 vs. 129.20 kJ/kg), so more refrigerant must circulate to remove the same 6.50 kW.

**2. Volumetric flow rate.** The compressor inlet volume flow rises **14.6%** (10.19 → 11.68 m³/h). This is much smaller than the mass-flow increase because R-1234yf vapor at 5 °C is denser (v₁ = 0.0482 vs. 0.0563 m³/kg), which partly offsets the extra mass.

**3. Compressor displacement.** With the same speed and volumetric efficiency, V̇₁ = η_v V_d N, so V_d,yf / V_d,134a = V̇₁,yf / V̇₁,134a = 11.68 / 10.19 = **1.146**. The compressor needs about **15% more displacement**.

**4. Compressor power.** Compressor power rises **10.6%** (1.79 → 1.98 kW). The work per kilogram is 17% lower for R-1234yf, but the 33.7% higher mass flow more than offsets it.

**5. Cooling COP.** COP falls **9.5%** (3.63 → 3.285). The same cooling now takes more compressor power, which means more engine load and higher fuel use.

**6. Condenser heat rejection.** Condenser heat rejection rises **2.3%** (8.29 → 8.48 kW). Because Q̇_c = Q̇ₑ + Ẇ_c and Q̇ₑ is fixed, the condenser only has to reject the extra 0.19 kW of compressor work.

**7. Operating pressures.**

| Pressure | R-134a | R-1234yf | Change | % Change |
|---|---|---|---|---|
| Evaporator, P₁ (bar abs) | 3.626 | 3.731 | 3.731 − 3.626 = +0.105 | +0.105 / 3.626 = +2.9% |
| Condenser, P₂ (bar abs) | 13.189 | 13.023 | 13.023 − 13.189 = −0.166 | −0.166 / 13.189 = −1.3% |
| Pressure ratio, P₂/P₁ | 3.64 | 3.49 | 3.49 − 3.64 = −0.15 | −0.15 / 3.64 = −4.1% |
| Valve pressure drop, P₃ − P₄ (bar) | 13.189 − 3.626 = 9.563 | 13.023 − 3.731 = 9.292 | −0.271 | −0.271 / 9.563 = −2.8% |

Every pressure changes by less than 5%. The two refrigerants have very similar pressure–temperature behavior, which is why R-1234yf can use the same pressure-rated hoses, seals, and heat exchangers.

**8. Why the compressor and expansion valve must change.** Keeping the cooling capacity and saturation temperatures the same does not keep the flow rates or work the same.

- **Compressor:** It must move about 15% more vapor volume, so it needs about 15% more displacement or a higher speed, and it draws about 11% more power. Its compression path is also different: the isentropic outlet falls inside the vapor dome (x₂ₛ = 0.972), and the actual discharge is only slightly superheated (≈ 53 °C, just above the 50 °C condensing temperature). This affects compressor design and lubrication.
- **Expansion valve:** It must pass 33.7% more mass flow across a slightly smaller pressure drop (9.29 vs. 9.56 bar), so it needs a different flow capacity. Thermostatic expansion valves are also calibrated to one refrigerant's pressure–temperature curve, so an R-134a valve would not meter R-1234yf correctly.

## Engineering Discussion

Converting from R-134a to R-1234yf at the same cooling capacity and saturation temperatures barely changes the system pressures (all within about 4%), so pressure-rated hoses, seals, and heat exchangers can largely stay the same. However, R-1234yf absorbs about 25% less heat per kilogram, so it requires about 34% more mass flow and about 15% more compressor displacement. Compressor power rises about 11% and COP falls about 9.5%, which makes the system less efficient. The condenser load increases only slightly (about 2%). The compressor therefore has to be resized for greater displacement, and the expansion valve has to be resized and recalibrated to pass more mass flow across a slightly smaller pressure drop and to match R-1234yf's pressure–temperature behavior.

*Note: This is a simplified thermodynamic comparison. Real automotive systems also involve pressure losses, superheat, subcooling, compressor maps, variable compressor speed, and heat-exchanger approach temperatures. Holding both saturation temperatures fixed isolates the effect of the refrigerant change.*
