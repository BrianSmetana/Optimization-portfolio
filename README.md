# Optimization Portfolio: Linear and Integer Programming in Python

Eight worked operations-research case studies, built while relearning the material from my applied math degree (Washington State University, 2023, operations research focus). Each notebook states a planning problem in plain language, writes the mathematical model, solves it with [PuLP](https://coin-or.github.io/pulp/) (CBC solver), and interprets the results the way a decision-maker would use them: what to do, what it's worth, and when the answer would change.

Most problems were also solved by hand (simplex, dual simplex, branch-and-bound) and the notebooks check that work against the solver. All data is made up for practice.

## Notebooks

| # | Notebook | Problem | Techniques | Key result |
|---|---|---|---|---|
| 01 | [Production planning](01_production_planning.ipynb) | How many of two sensor units to build with limited machining and testing hours | LP, shadow prices, RHS and objective ranging, pricing out a new product, final tableau | \$26,000/week; testing time worth \$200/hr (valid 55–100 hrs); a new product only pays above \$500/unit |
| 02 | [Transportation](02_transportation.ipynb) | Ship crates from 3 depots to 4 bases at minimum cost, then test what-ifs | LP, duals and reduced costs, scenario analysis, fixed-cost binary decision (MIP) | \$39,900/week; a truck-size cap costs \$4,000/week; opening a new depot saves \$4,400/week net and pays off up to a \$6,400/week fixed cost |
| 03 | [Branch-and-bound](03_branch_and_bound.ipynb) | A 3-variable integer program solved node by node | LP relaxation, branching, incumbents and bounds, pruning, integrality gap | z\* = 21 at (2, 2, 1) vs LP bound 22 |
| 04 | [Assignment](04_assignment.ipynb) | Assign 4 engineers to 4 test campaigns to minimize total days | Binary assignment model, integer property of the LP | 15 days vs 20 for a greedy hand assignment |
| 05 | [Staffing](05_staffing.ipynb) | Fewest analysts to cover daily demand with 5-on/2-off shifts | Start-day variables, wraparound constraints, IP vs LP | 10 analysts (LP says 9.67; proven minimum from 46 analyst-days ÷ 5) |
| 06 | [Multi-period production](06_multi_period.ipynb) | Four-week build plan with capacity limits, rising unit cost and holding cost | Inventory balance constraints, marginal cost of demand and capacity | \$37,480; an extra unit of week-4 capacity saves \$7 |
| 07 | [Network flows](07_network_flows.ipynb) | Fastest convoy route and maximum convoys/day through a road network | Shortest path, max flow, max-flow min-cut, upgrade analysis | 13 hours; 14 convoys/day; two minimum cuts mean single-road upgrades are wasted, both together give 15 |
| 08 | [Lot sizing and capacity](08_lot_sizing_and_capacity.ipynb) | When to order parts and set up production, trading order fees against holding cost, with and without a weekly capacity limit | Lot-sizing MIP, big-M setup links, LP relaxation and integrality gap, capacity sweep | \$130 vs \$200 for lot-for-lot (35% cheaper); LP bound \$98; capacity worth most when it removes a setup, no value past 65/week |

## Running the notebooks

Open any notebook in [Google Colab](https://colab.research.google.com/) (File → Upload notebook) or Jupyter and run all cells. The first cell installs PuLP:

```python
!pip install "pulp<4" -q
```

PuLP 4.x changed its variable API, so these notebooks pin version 3.x. If a `lowBound` or `cat` error appears, run that cell, then restart the session (Runtime → Restart session) and run all cells again.

## Skills shown

- Formulating LPs, IPs and MIPs from a business description (decision variables, objective, constraints, logical and fixed-cost constraints with binary variables)
- Sensitivity analysis: shadow prices, reduced costs, ranging, complementary slackness, verified by re-solving
- Recognizing when the LP relaxation is already integer (transportation, assignment, network flow) and when integer programming is required (staffing, fixed costs, setups), and keeping big-M constraints tight so the relaxation stays strong
- Translating solver output back into the simplex tableau and into plain-language recommendations
- Python: PuLP, SciPy `linprog`, pandas

Related work: a C++ simplex and Benders decomposition solver for supply-chain planning under uncertainty, tested on 91 Netlib problems.
