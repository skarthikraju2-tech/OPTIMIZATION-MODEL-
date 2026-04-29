# OPTIMIZATION MODEL

This repository contains a Jupyter notebook that solves a business optimization problem using linear programming with the PuLP library.

## Project Summary
- Business problem: production planning for two products
- Goal: maximize profit subject to labor and material constraints
- Solver: PuLP with the default CBC solver
- Deliverable: `optimization_model.ipynb`

## What is included
- problem setup and business description
- decision variables and constraints
- objective function formulation
- PuLP model creation and solution
- visualization of results
- saved CSV output files
- business insights and conclusion

## Files
- `optimization_model.ipynb` — the full notebook workflow
- `optimization_results.csv` — optimal product quantities and profit
- `resource_utilization.csv` — resource usage and utilization rates
- `optimization_summary.csv` — summary of the optimal solution

## How to run
1. Open `optimization_model.ipynb` in Jupyter or VS Code.
2. Run all cells from top to bottom.
3. Inspect the output and the generated charts.
4. Review the saved CSV files for the final results.

## Notes
- The notebook installs required Python packages automatically if they are missing.
- The model is implemented using PuLP, which is appropriate for linear programming tasks.

