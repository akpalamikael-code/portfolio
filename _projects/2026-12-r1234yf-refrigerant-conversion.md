---
layout: project
title: R-1234yf Refrigerant Conversion for an Automobile A/C System
description: Thermodynamic analysis of replacing R-134a with a low-GWP refrigerant at fixed cooling capacity
technologies: [Thermodynamics, Vapor-Compression Cycles, Property Tables]
featured: false
image: /assets/images/function-graph.png
imagealt: Pressure-enthalpy diagram of a vapor-compression refrigeration cycle
---

## Background

Automotive air conditioning ran on R-134a for decades, but its high global
warming potential pushed regulators and manufacturers toward replacements.
R-1234yf became the leading candidate because its saturation pressures sit
close enough to R-134a's that the overall architecture can stay the same.

"Close enough" is doing real work in that sentence. This project quantifies
what the swap actually costs, by holding the cooling service completely fixed
and letting only the working fluid change.

## System and assumptions

A conventional vapor-compression cycle: compressor, condenser, expansion
valve, evaporator, with the refrigerant following 1 to 2 to 3 to 4 and back
to 1.

- Steady-state operation
- Negligible pressure loss in the heat exchangers and connecting lines
- Saturated vapor enters the compressor (zero suction superheat)
- Saturated liquid leaves the condenser (zero subcooling)
- Isenthalpic expansion valve, h4 = h3
- Compressor isentropic efficiency of 0.75 for both refrigerants
- Negligible kinetic and potential energy changes

## Fixed design requirements

| Parameter | Value |
|---|---|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5 °C |
| Condenser saturation temperature | 50 °C |
| Compressor isentropic efficiency | 0.75 |

Both saturation temperatures are held constant through the conversion. In a
real vehicle the condenser temperature floats with ambient conditions and
airflow, so pinning it here is what isolates the effect of the refrigerant
itself.

## Method

1. Read the saturation pressures at 5 °C and 50 °C from the property tables.
2. Fix state 1 as saturated vapor at 5 °C and state 3 as saturated liquid at
   50 °C.
3. Apply h4 = h3 and find the quality at the evaporator pressure.
4. Set s2s = s1 at the condenser pressure to locate the isentropic discharge,
   then apply the isentropic efficiency to get the actual discharge enthalpy.
5. Compute refrigerating effect, mass flow rate, compressor power, COP,
   condenser heat rejection, and compressor inlet volumetric flow.

## R-134a baseline

| Quantity | Value |
|---|---|
| Evaporator pressure | 3.626 bar |
| Condenser pressure | 13.189 bar |
| Refrigeration effect | 129.20 kJ/kg |
| Mass flow rate | 0.05031 kg/s |
| Compressor power | 1.79 kW |
| Cooling COP | 3.63 |
| Condenser heat rejection | 8.29 kW |
| Compressor inlet volume flow | 10.19 m³/h |
| Pressure ratio | 3.64 |

## R-1234yf operating pressures

From the R-1234yf saturated-temperature table:

| | R-134a | R-1234yf |
|---|---|---|
| Evaporator pressure | 3.626 bar | 3.731 bar |
| Condenser pressure | 13.189 bar | 13.023 bar |
| Pressure ratio | 3.64 | 3.49 |

R-1234yf runs slightly higher on the low side and slightly lower on the high
side, which is one of the main reasons it was viable as a substitute rather
than requiring a clean-sheet system.

## One result worth flagging

For R-134a, isentropic compression from saturated vapor at 5 °C ends in the
superheated region, so the discharge state comes straight out of the
superheated table. For R-1234yf it does not. The entropy of saturated vapor
at 5 °C is lower than the entropy of saturated vapor at 50 °C, so the
isentropic discharge state falls *inside* the vapor dome and has to be
located with a quality calculation instead.

The actual discharge, after the 75% isentropic efficiency is applied, lands
back in superheat.

## Results and discussion

*Analysis in progress. Full state table, performance comparison, and
discussion of the required compressor and expansion-valve changes to follow.*
