# Inventory Lab 0.6.0 — Model reference

## Inventory position and replenishment

Inventory position = on-hand stock + outstanding replenishment quantities − backlog. At day zero and after daily demand, orders of Q units are placed repeatedly while inventory position is at or below R.

## Demand and supply

Daily demand and lead times are sampled independently. Normal draws are clipped at zero; stochastic draws are rounded to integers. Existing arrivals precede daily demand; newly placed zero-lead orders arrive after demand. Unfilled demand is backlogged, not lost.

## Service indicators

Fill rate is the fraction of demand units immediately supplied. Cycle service is the fraction of completed intervals between order-placement days without unfilled demand or initial backlog. Initial and unfinished intervals are excluded. Multiple orders on one day count as one cycle.

## Costs

Ordering and purchasing costs are charged when an order is placed. Holding and backlog costs are assessed using end-of-day quantities. Initial inventory purchase cost is excluded.

Policy cost/day = (ordering + holding + backlog costs) / elapsed days.

Total cost additionally includes purchasing. Since purchasing at placement can vary across finite-horizon policies, these two objectives need not produce identical rankings.

## Statistics

Sample standard deviations require at least two observations. Replication confidence intervals use a Student t approximation. Paired differences compare policy B minus policy A using common random streams. Missing service observations are excluded, rather than treated as zero. No warm-up is removed.

Experiments measure finite-horizon performance, not necessarily steady-state performance. Confidence intervals do not guarantee statistical superiority or a globally optimal policy.

The separate instructor edition provides reference calculations for assessment; no optimization algorithm or private reference data is distributed with the student edition.
