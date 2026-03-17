# Parametric Moth Foil Design & CFD Toolkit

A parametric design and analysis toolkit for **Moth foils**, combining:

- CadQuery-based geometry generation  
- OpenFOAM CFD simulation  
- ParaView post-processing & visualization  

The goal is to enable fast iteration of foil geometries, from **concept -> CAD -> CFD -> NEW iteration**.

---

## Overview

This project provides a structured workflow to:

1. Define foil geometry parametrically (planform, sections, gullwing, etc.)
2. Generate 3D CAD models using CadQuery
3. Export geometries for CFD
4. Run simulations in OpenFOAM
5. Analyse results in ParaView

It is designed to support:
- Rudder foil design  
- Main horizontal foil design (no flap integration yet...) 
- Main vertical foil design  
- Future optimisation workflows (GA / surrogate models)

---

## Workflow
