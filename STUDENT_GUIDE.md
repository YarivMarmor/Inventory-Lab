# Student guide — v0.6.0

Run **InventoryLab-Student.exe** (never the instructor executable). Choose **Student**, then **Load assignment**. Select the JSON from your instructor and enter your student ID. Read the instructions window; reopen it with **Instructions**. The header identifies your task, student ID and required replication count. Only instructor-permitted parameters can be edited. Explore policies with Run, Step or Fast run to end; use comparison if enabled. The simulator provides observations, not optimal policy recommendations.

Enter your final permitted decisions and select **Save submission**. Review the confirmation, then save the suggested JSON file. The program runs the required replications with the submitted configuration. Upload that JSON to the course site, without editing it. A submission is distinct from a daily CSV export. Never request the instructor's private key. A valid replay does not prove who performed the work.


## Step-by-step assignment checklist

1. Obtain InventoryLab-Student.exe and the assignment JSON from your instructor. Keep the original JSON unchanged.
2. Open the executable, select Student, and click Load assignment.
3. Enter your own student ID exactly as required by the course. Confirm the assignment title and required replication count.
4. Read Instructions. Locked fields define the common experimental conditions; edit only permitted decisions.
5. Use Run for animation, Step for a single day, or Fast run to end for a complete experiment. Reset before repeating an experiment. See [Quick start](QUICK_START.md) for every input field and output definition.
6. Inspect inventory, backlog, service and policy cost. If enabled, use Compare policies / replications to compare your own candidate decisions under paired random streams.
7. Select your final policy, click Save submission, review the confirmation and save the JSON.
8. Upload the submission JSON to the course site. Do not substitute the daily CSV or the original assignment file.

## Reading the results

- Policy cost excludes purchases and includes ordering, holding and backlog costs. Compare daily averages using the same horizon.
- Fill rate measures immediately fulfilled demand units; cycle service uses completed order-placement intervals.
- A single random run is not conclusive. Replications help quantify uncertainty.
- The instructor may independently evaluate submissions on different random seeds. The student edition does not provide optimal policy recommendations.

## Troubleshooting

If controls are clipped, maximize the window, use Fit or scroll. If an assignment cannot be opened, verify that you selected the original assignment JSON rather than an earlier submission or a CSV. If comparison is unavailable, check whether your instructor permitted it. Do not alter the assignment or submission JSON manually.
