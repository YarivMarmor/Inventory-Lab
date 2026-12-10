# Inventory Lab 0.6.0 — Quick start

Inventory Lab is an educational desktop simulator for stochastic (R,Q) inventory management.

## 1. Install and open

Windows: [Download InventoryLab-Student.exe](https://github.com/YarivMarmor/Inventory-Lab/releases/latest/download/InventoryLab-Student.exe). Open the downloaded EXE; no Python installation is needed.

- Students: InventoryLab-Student.exe. Choose Free Lab for independent practice or Student to load a course assignment.
- Instructors: InventoryLab-Instructor.exe. Keep this edition and the instructor source private if students should not have access to optimization.

## 2. Fill in the simulation parameters

Use consistent units: demand in units/day, lead time and horizon in days, and all costs in the same currency.

| Section | Field | Meaning | Example |
|---|---|---|---|
| Demand / day | Distribution | Constant, Uniform or Normal | Normal |
| | Mean | Average daily demand before rounding/clipping | 20 |
| | Std. deviation | Input demand standard deviation | 5 |
| Lead time / days | Distribution | Constant, Uniform or Normal | Normal |
| | Mean | Average delivery delay before rounding/clipping | 4 |
| | Std. deviation | Input lead-time standard deviation | 1 |
| Inventory policy | Reorder point R | Order trigger based on inventory position | 80 |
| | Order quantity Q | Units per replenishment order; positive integer | 100 |
| | Initial stock | Units available at the beginning | 150 |
| Costs | Per order | Fixed cost per replenishment order | 50 |
| | Per unit | Purchase cost per unit ordered | 10 |
| | Holding / unit / day | Cost of holding one unit for one day | 0.2 |
| | Backlog / unit / day | Cost of one outstanding unit for one day | 2 |
| Experiment | Horizon (days) | Number of simulated days | 365 |
| | Random seed | Integer controlling reproducible random streams | 42 |

These are example inputs for Free Lab, not recommended or optimal decisions. In a course assignment, change only fields unlocked by the instructor.

Constant ignores standard deviation. Uniform uses bounds mean ± sqrt(3) × SD; its lower bound must be nonnegative. Normal draws are clipped at zero. Stochastic draws are rounded to integers, so realized moments may differ from inputs.

## 3. Run and observe

- Run animates the simulation. Pause suspends it; Step advances one day.
- Fast run to end completes the horizon without waiting for animation.
- Reset restarts the experiment. Changing parameters and starting a run creates a new experiment.
- Fit adjusts display scaling; use scrollbars if controls exceed the window.
- Select Inventory, Demand histogram, Lead time histogram or Costs in the chart selector. Toggle individual series as needed.
- Export daily CSV saves the daily trajectory for external analysis.

## 4. Interpret the outputs

Inventory position = on-hand + on-order − backlog. The reorder rule places orders while inventory position is at or below R. Demand that cannot be fulfilled immediately becomes backlog.

Fill rate is the fraction of demand units supplied immediately. Cycle service is the fraction of completed order-placement intervals without shortage under the simulator's operational definition. See [Model reference](MODEL_REFERENCE.md).

Policy cost/day = (ordering + holding + backlog costs) / elapsed days. Purchase cost is excluded from this decision metric but remains part of total cost. Cost curves are cumulative; daily averages are reported separately.

## 5. Compare policies

Open Compare policies / replications, specify an alternative R and Q and select the replication count. Shared random streams allow paired comparisons. Read the mean difference and its confidence interval rather than assuming that the smaller observed mean is necessarily superior. This feature may be disabled in a course assignment.

## 6. Course workflows

- [Student guide](STUDENT_GUIDE.md): load the assignment JSON, enter your student ID, experiment, then Save submission and upload the resulting JSON. A daily CSV is not a submission.
- Instructors: contact the developer for the separate instructor edition and its documentation.

## 7. Model limitations

This simulator uses daily review, integer quantities, finite horizons and backorders. No warm-up is removed. The instructor analytical reference is a stationary approximation; simulation search is bounded and heuristic. Neither reference should be described as a proven global optimum of the finite-horizon simulator. Verification does not establish student identity.

## Display size and accessibility

The main window is divided into inputs on the left and the supply-chain animation, KPI cards, charts and statistics on the right. Maximize the window if needed. **Display size** offers Auto, 75%, 90%, 100%, 125%, 150%, 175% and 200%. Select **Fit** after changing monitors or window size to recalculate the automatic scale. The scale is not continuously recalculated during resizing. Use the vertical and horizontal scrollbars when the content exceeds the viewport; the mouse wheel scrolls vertically and Shift+wheel scrolls horizontally (outside input widgets).

## First-run practice checklist

Use Free Lab for the first experiment, without loading a course assignment. Enter the illustrative settings in the parameter table, use Step to observe a single day, Run to watch replenishments, and Pause to inspect the current state. Choose Fast run to end for a complete horizon. Switch between Inventory, Demand histogram, Lead time histogram and Costs. For Inventory and Costs, use the visible-series controls and history selector. Export daily CSV if you need the underlying observations. Reset before starting a new experiment with the same inputs. Changing parameters and starting a run also starts a new experiment.

If your instructor supplied an assignment, switch to Student and follow the Student Guide instead. An assignment may disable policy comparison or lock input fields.

## Download and version compatibility

Check the version shown in the window title. Version 0.6.0 has a known assignment-loading defect in the student executable. Use version 0.6.1 or later for assessed assignments when available in the public Releases page. The corrected 0.6.1 development build has passed automated tests and a classroom workflow check; public publication is a separate step. If a browser blocks an executable, do not disable security protection; contact the instructor or developer for assistance.
