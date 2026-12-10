# Inventory Lab

**Interactive educational software for stochastic inventory management**

Inventory Lab is a Windows desktop teaching tool for exploring the dynamics of an (R,Q) replenishment policy under uncertain demand and lead times. It is designed for industrial engineering, operations management and related courses.

Developed by Dr. Yariv N. Marmor, Braude College of Engineering, Karmiel, Israel.

## Download

**Release notice:** The public v0.6.0 student executable has a known assignment-loading defect. The fix is included in development version 0.6.1, which has passed automated tests and classroom workflow validation. Do not use v0.6.0 for assessed assignments; the corrected public release is pending.

**[Download InventoryLab-Student.exe for Windows](https://github.com/YarivMarmor/Inventory-Lab/releases/latest/download/InventoryLab-Student.exe)**

Current release: [v0.6.0](https://github.com/YarivMarmor/Inventory-Lab/releases/tag/v0.6.0). Download the EXE directly; no ZIP extraction is necessary.

No Python installation is required for the Windows executable.

## Student edition

- Animated inventory and replenishment simulation.
- Constant, Uniform and Normal demand and lead-time inputs.
- Adjustable reorder point R, order quantity Q, initial stock and cost parameters.
- Inventory trajectories, demand and lead-time histograms, cost and service measures.
- Paired policy comparisons with repeated simulation runs and confidence intervals.
- Course assignment loading and submission export.
- Daily history export to CSV.

## Instructor edition

A separate edition supports assignment creation, private analytical and simulation-based reference policies, submission verification, common-seed evaluation, class ranking and graphical analysis. It is not included in the public student download. Instructors interested in using it may contact the developer.

## Getting started

1. Open the Student executable and select Free Lab for independent practice.
2. Set the demand distribution, lead-time distribution, R, Q, initial inventory, cost parameters, simulation horizon and seed.
3. Select Run, Step or Fast run to end.
4. Examine the inventory, cost and service results.
5. For a course assignment, select Student, load the assignment JSON supplied by your instructor and follow its instructions. Save the resulting submission JSON.

## User documentation

- [Quick start and parameter definitions](QUICK_START.md)
- [Student assignment guide](STUDENT_GUIDE.md)
- [Simulation model and metric definitions](MODEL_REFERENCE.md)

## Model scope

The simulator uses discrete daily review, integer demand and lead times, and backorders rather than lost sales. Inventory position is on-hand inventory plus outstanding replenishments minus backlog. Orders are placed while inventory position is at or below R. Policy cost excludes purchase cost and includes ordering, holding and backlog costs. Experiments are finite-horizon simulations without warm-up removal.

The instructor analytical reference is a stationary approximation; the bounded simulation search is heuristic, not a guarantee of a global optimum. The student edition does not provide optimization recommendations.

## Distribution and support

The public repository is intended for documentation and student executable distribution; the development source and instructor edition remain private. Usage terms will be specified before formal release.

For feedback and bug reports, use the [Issues page](https://github.com/YarivMarmor/Inventory-Lab/issues). Do not upload student submissions, personal identifiers, private keys or instructor profiles.
