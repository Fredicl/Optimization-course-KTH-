# CLAUDE.md — Optimization Course KTH

This file provides guidance for AI assistants (and contributors) working in this repository.

## Project Overview

This repository contains coursework, assignments, and projects for an optimization course at KTH Royal Institute of Technology (Stockholm, Sweden). The focus is on mathematical and numerical optimization methods, which may include:

- Linear programming (LP)
- Nonlinear programming (NLP)
- Convex optimization
- Integer programming (IP / MIP)
- Gradient-based and derivative-free methods
- Heuristic and metaheuristic algorithms

## Repository State

This repository is newly initialized. As course materials are added, update this file to reflect:
- The actual directory structure
- Which programming languages and solvers are used
- How to run code and reproduce results

## Expected Directory Structure (to be updated as content is added)

```
Optimization-course-KTH-/
├── CLAUDE.md               # This file
├── README.md               # Human-facing project overview
├── assignments/            # Problem sets and homework
│   ├── hw1/
│   └── hw2/
├── labs/                   # Lab sessions
├── project/                # Final project (if applicable)
├── notebooks/              # Jupyter notebooks for exploration
├── src/                    # Shared utility code
└── requirements.txt        # Python dependencies (if Python is used)
```

## Languages and Tools

Update this section once the course tools are determined. Common choices for KTH optimization courses:

- **Python** (most common): NumPy, SciPy, CVXPY, PuLP, Pyomo
- **Julia**: JuMP.jl, Optim.jl
- **MATLAB**: Optimization Toolbox
- **Solvers**: GLPK, CBC, Gurobi, CPLEX, IPOPT, MOSEK

## Development Setup

### Python (if applicable)

```bash
# Create a virtual environment
python3 -m venv .venv
source .venv/bin/activate   # Linux/macOS
.venv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt

# Run a Jupyter notebook
jupyter notebook
```

### Julia (if applicable)

```bash
julia --project=.
] instantiate   # Install packages from Project.toml
```

## Running Code

- Prefer self-contained scripts or notebooks per assignment
- Document solver settings (tolerances, time limits) at the top of each file
- Include a brief problem statement or reference at the top of each solution file

## Code Conventions

### General

- Keep solutions readable: optimization problems should closely mirror the mathematical formulation
- Comment variable definitions with their mathematical meaning (e.g., `x  # decision variable: units produced`)
- Use descriptive names for decision variables and constraints

### Python

- Follow PEP 8 style
- Prefer `cvxpy` for convex problems, `scipy.optimize` for general nonlinear problems, and `pulp`/`pyomo` for LP/MIP
- Format code with `black` if available:
  ```bash
  black .
  ```
- Run linting with `flake8` or `ruff`:
  ```bash
  ruff check .
  ```

### Notebooks

- Clear all outputs before committing (to keep diffs clean):
  ```bash
  jupyter nbconvert --clear-output --inplace notebooks/*.ipynb
  ```
- Number notebooks by topic or assignment (e.g., `01_linear_programming.ipynb`)

## Git Workflow

- Use descriptive commit messages: `Add LP formulation for assignment 2`
- Commit working solutions, not just partial attempts
- Do not commit large binary files (solver logs, compiled artifacts)
- Add a `.gitignore` appropriate for the languages used

### Typical `.gitignore` entries

```
__pycache__/
*.pyc
.venv/
*.ipynb_checkpoints/
*.log
*.lp
*.sol
```

## Testing and Verification

- For each optimization problem, verify:
  1. The solver reports optimal (or feasible) status
  2. The objective value matches expected results from problem statement or textbook
  3. All constraints are satisfied (check numerically, not just by inspection)
- Include an assertion or print statement that confirms the solve status:
  ```python
  assert problem.status == "optimal", f"Solver status: {problem.status}"
  ```

## Key Notes for AI Assistants

- This repository is for a university optimization course — solutions should be mathematically correct and pedagogically clear, not just working code
- Always check solver status before using solution values
- When formulating problems, clearly distinguish between parameters (data) and decision variables
- Prefer standard formulations that match textbook notation where possible
- Do not add unnecessary complexity; prefer simple, readable implementations over highly optimized ones
- When the repository gains content, re-analyze the actual files and update this CLAUDE.md accordingly
